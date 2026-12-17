# go-moengage

SDK de Go para integrar con la plataforma [MoEngage](https://www.moengage.com/), orientado al envío de alertas transaccionales vía SMS y WhatsApp a través de la API de MoEngage Inform.

## Requisitos

- **Go 1.19** o superior
- Credenciales de acceso a MoEngage (App ID, Inform API Key)

## Instalación

```bash
go get github.com/waynimovil/go-moengage@v0.0.6
```

## Configuración

El cliente puede inicializarse de dos maneras: **desde variables de entorno** (recomendado) o **de forma manual**.

### Variables de entorno

| Variable               | Requerida | Descripción                                        |
|------------------------|-----------|----------------------------------------------------|
| `MOENGAGE_BASE_URL`    | ✅ Sí     | URL base de la API MoEngage (ej: `api-01.moengage.com`) |
| `MOENGAGE_APP_ID`      | ✅ Sí     | App ID de tu cuenta MoEngage                       |
| `MOENGAGE_INFORM_KEY`  | No        | API Key para el servicio Inform (SMS/WhatsApp)     |
| `MOENGAGE_DATA_KEY`    | No        | API Key para el servicio de datos                  |
| `MOENGAGE_PUSH_KEY`    | No        | API Key para notificaciones push                   |

### Inicialización desde variables de entorno

```go
package main

import (
    "context"
    "fmt"
    "log"

    pkg "github.com/waynimovil/go-moengage/pkg"
)

func main() {
    // Requiere MOENGAGE_BASE_URL y MOENGAGE_APP_ID definidos en el entorno
    client, err := pkg.NewClientFromEnv()
    if err != nil {
        log.Fatalf("error al crear cliente: %v", err)
    }

    _ = client
    fmt.Println("Cliente inicializado correctamente")
}
```

### Inicialización manual

```go
client, err := pkg.NewClient("https://api-01.moengage.com", "TU_APP_ID")
if err != nil {
    log.Fatalf("error al crear cliente: %v", err)
}
```

También se pueden pasar opciones adicionales para configurar las API Keys:

```go
client, err := pkg.NewClient(
    "https://api-01.moengage.com",
    "TU_APP_ID",
    func(c *pkg.Client) {
        // Acceso indirecto vía NewClientFromEnv, o extender según necesidad
    },
)
```

## Uso

### Enviar alerta por SMS

```go
package main

import (
    "context"
    "fmt"
    "log"

    pkg "github.com/waynimovil/go-moengage/pkg"
    "github.com/waynimovil/go-moengage/pkg/models"
)

func main() {
    client, err := pkg.NewClientFromEnv()
    if err != nil {
        log.Fatalf("error al crear cliente: %v", err)
    }

    alert := models.Alert{
        ID:            "alerta_sms_bienvenida", // snake_case obligatorio
        UserID:        "usuario_123",
        TransactionID: "txn_abc456",
        Content: models.AlterPayloads{
            SMS: models.SMS{
                Recipient:  "+5491112345678",
                Attributes: map[string]string{"nombre": "Juan"},
            },
        },
    }

    // Validar antes de enviar
    if err := alert.Validate(); err != nil {
        log.Fatalf("alerta inválida: %v", err)
    }

    ctx := context.Background()
    resp, details, err := client.Inform.SendAlert(ctx, alert)
    if err != nil {
        log.Printf("error HTTP: %v", err)
        log.Printf("detalle error: %s (código: %s)", details.ErrorResponse.Message, details.ErrorResponse.ErrorCode)
        return
    }

    fmt.Printf("Alerta enviada. RequestID: %s, Mensaje: %s\n", resp.RequestID, resp.Message)
}
```

### Enviar alerta por WhatsApp (opcional)

El campo `WhatsApp` es opcional. Si se incluye, el mensaje se enviará también por WhatsApp.

```go
alert := models.Alert{
    ID:            "alerta_wp_confirmacion",
    UserID:        "usuario_123",
    TransactionID: "txn_xyz789",
    Content: models.AlterPayloads{
        SMS: models.SMS{
            Recipient:  "+5491112345678",
            Attributes: map[string]string{"monto": "1500"},
        },
        WhatsApp: &models.WhatsApp{
            Recipient:  "+5491112345678",
            Attributes: map[string]string{"monto": "1500"},
        },
    },
}
```

## Modelos principales

### `models.Alert`

| Campo           | Tipo            | Requerido | Descripción                                        |
|-----------------|-----------------|-----------|----------------------------------------------------|
| `ID`            | `string`        | ✅        | Identificador del template (formato `snake_case`)  |
| `UserID`        | `string`        | ✅        | ID del usuario destinatario                        |
| `TransactionID` | `string`        | ✅        | ID único de la transacción                         |
| `Content`       | `AlterPayloads` | ✅        | Contenido del mensaje por canal                    |

### `models.AlterPayloads`

| Campo      | Tipo        | Requerido | Descripción                              |
|------------|-------------|-----------|------------------------------------------|
| `SMS`      | `SMS`       | ✅        | Payload para envío por SMS               |
| `WhatsApp` | `*WhatsApp` | No        | Payload opcional para envío por WhatsApp |

### `models.SMS` / `models.WhatsApp`

| Campo        | Tipo          | Descripción                                |
|--------------|---------------|--------------------------------------------|
| `Recipient`  | `string`      | Número de teléfono destinatario            |
| `Attributes` | `interface{}` | Atributos personalizados del mensaje       |

## Validaciones

El método `alert.Validate()` verifica:

- `ID`, `UserID` y `TransactionID` no estén vacíos.
- `Content.SMS` esté presente (requerido).
- `ID` tenga formato **snake_case** (solo minúsculas, números y guiones bajos).

```go
if err := alert.Validate(); err != nil {
    // Manejar error de validación
}
```

## Manejo de errores

`SendAlert` devuelve tres valores:

```go
resp, details, err := client.Inform.SendAlert(ctx, alert)
```

| Valor     | Tipo                      | Descripción                              |
|-----------|---------------------------|------------------------------------------|
| `resp`    | `AlertSuccessResponse`    | Respuesta exitosa con `Message` y `RequestID` |
| `details` | `ResponseDetails`         | Detalles HTTP y error estructurado       |
| `err`     | `error`                   | Error de red o de procesamiento          |

En caso de error de la API, `details.ErrorResponse` contiene:

```go
type RequestError struct {
    Message   string // descripción del error
    ErrorCode string // código de error MoEngage
    RequestId string // ID del request para soporte
}
```

## Logging

El SDK incluye un helper de logging con niveles:

```go
import "github.com/waynimovil/go-moengage/helpers"

helpers.Log(helpers.Info, "mensaje informativo")
helpers.Log(helpers.Error, "algo salió mal")
helpers.Log(helpers.Warning, "advertencia")
helpers.Log(helpers.Debug, "depuración")
```

Los niveles disponibles son: `Info`, `Error`, `Warning`, `Debug`.

## Verificación del módulo

```bash
# Verificar instalación
go list -m github.com/waynimovil/go-moengage@v0.0.6

# Descargar dependencias
go mod tidy

# Compilar sin ejecutar
go build ./...
```

## Estructura del proyecto

```
go-moengage/
├── pkg/
│   ├── client.go          # Client principal: NewClient, NewClientFromEnv
│   ├── inform/
│   │   └── inform.go      # Interfaz Inform y Channel.SendAlert
│   ├── models/
│   │   ├── common.go      # Tipos base, Validatable, ResponseDetails
│   │   └── data.go        # Alert, AlterPayloads, SMS, WhatsApp
│   └── exceptions/
│       └── exceptions.go  # CreateClientException
├── internal/
│   └── http_handler.go    # Manejo HTTP interno (headers, auth, requests)
├── helpers/
│   └── log.go             # Logger con niveles
├── go.mod
└── go.sum
```

## Licencia

Ver archivo [LICENSE](LICENSE).
