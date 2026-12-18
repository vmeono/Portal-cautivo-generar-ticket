<p align="center">
  <img src="assets/logo.png" alt="JandUP Network Logo" width="120" />
</p>

<h1 align="center">Portal-cautivo-generar-ticket</h1>

<p align="center">
  <strong>JandUP Network — Generador, Impresor A4 y Monitor en Vivo de Tickets Wi-Fi para MikroTik Hotspot</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Plataforma-Windows%2010%20%2F%2011-0284c7?style=flat-square&logo=windows" alt="Windows" />
  <img src="https://img.shields.io/badge/RouterOS-API%20Puerto%208728-0f172a?style=flat-square" alt="MikroTik API" />
  <img src="https://img.shields.io/badge/Versi%C3%B3n-1.0-16a34a?style=flat-square" alt="Versión 1.0" />
  <img src="https://img.shields.io/badge/Instalaci%C3%B3n-Portable%20(.exe)-f59e0b?style=flat-square" alt="Portable" />
</p>

---

## Descarga directa

No requiere instalar Python ni dependencias adicionales. Solo descarga el ejecutable portable y ábrelo en una carpeta dedicada:

<p align="center">
  <a href="https://github.com/vmeono/Portal-cautivo-generar-ticket/raw/main/JandUP_Tickets.exe">
    <img src="https://img.shields.io/badge/%E2%AC%87%EF%B8%8F%20Descargar-JandUP__Tickets.exe-0284c7?style=for-the-badge" alt="Descargar JandUP_Tickets.exe" />
  </a>
</p>

> **Nota:** Al tratarse de un ejecutable independiente no firmado comercialmente, Windows Defender SmartScreen puede mostrar una advertencia la primera vez. Haz clic en **"Más información"** → **"Ejecutar de todas formas"**. Se recomienda colocar `JandUP_Tickets.exe` dentro de su propia carpeta (por ejemplo `C:\JandUP_Tickets\`) para que almacene ahí su configuración y hojas A4 generadas.

---

## Vista previa del programa

<p align="center">
  <img src="assets/captura_programa.png" alt="Interfaz principal de JandUP Network - Generador y Monitor de Tickets" width="100%" />
</p>

---

## ¿Qué hace esta aplicación?

**JandUP Tickets** es una herramienta de escritorio para Windows diseñada para administradores de redes Wi-Fi con **Portal Cautivo (Hotspot) en MikroTik RouterOS**. Se conecta directamente a la API nativa del router (puerto `8728`) para crear lotes de códigos PIN, imprimirlos ordenadamente en hojas A4, validar el estado de cualquier ticket al instante y controlar a los usuarios conectados en tiempo real.

### Funcionalidades principales

| Módulo | Descripción |
| :--- | :--- |
| **Conexión directa a MikroTik** | Conexión mediante API RouterOS (`8728`) compatible con autenticación moderna y legacy. Permite probar y guardar credenciales de forma local. |
| **Generación de tickets por lotes** | Crea de **1 a 300 códigos PIN** por lote con prefijo personalizable (ej. `A`) y longitud configurable (4 a 10 dígitos), evitando duplicados con usuarios existentes en el router. Detecta automáticamente los perfiles del Hotspot (por ejemplo, `1 Hora`, `2 Horas`). |
| **Cola de "Pendientes por imprimir"** | Los códigos nuevos se acumulan en una cola separada de los ya impresos, evitando reimprimir o mezclar lotes anteriores. Incluye opción para marcar los usuarios existentes en el MikroTik como ya impresos. |
| **Impresión en hojas A4** | Genera una hoja HTML lista para imprimir desde el navegador (escala 100%) con logotipo, plan, código PIN en alto contraste, dominio del portal cautivo y número de WhatsApp del negocio. |
| **Verificador rápido de PIN** | Consulta en vivo al MikroTik y al historial local para indicar si un ticket está **Disponible (sin usar)**, **Activo / En uso**, **Usado / Desconectado**, **Bloqueado**, **Vencido / Eliminado** o **No válido**. |
| **Monitor y Control en Vivo** | Tabla con auto-actualización cada 3 segundos y códigos de color (verde: generando tráfico, azul: conectado sin tráfico, amarillo: desconectado, rojo: bloqueado). Muestra IP, MAC, consumo (subida/bajada), velocidad actual y tiempo restante. |
| **Acciones de control en vivo** | Desde el monitor puedes **Detener servicio (desconectar sesión y cookie)**, **Bloquear código**, **Reincorporar (desbloquear)**, **Eliminar por completo** (usuario + sesión + scheduler de expiración) o **Reimprimir**. |

---

## Formatos de impresión A4 soportados

Desde la pestaña **Generar e Imprimir (Lotes)** puedes elegir el diseño que mejor se adapte a tu corte:

- `5 x 2.5 cm (30 por A4)` — formato compacto horizontal *(predeterminado)*.
- `2.5 x 5 cm vertical (30 por A4)` — formato compacto vertical.
- `18 por hoja (3x6)` — tarjetas medianas.
- `24 por hoja (3x8)` — tarjetas intermedias.

> Puedes personalizar el **WhatsApp impreso en los tickets** y el **dominio del portal cautivo** desde el menú superior: `Configuración` → `Datos del cliente y portal...`.

---

## Requisitos previos

### En la PC (Administrador)
- **Sistema operativo:** Windows 10 o Windows 11 (64 bits).
- **Red:** Conectada a la red de administración (LAN) con alcance a la IP del MikroTik.
- **Navegador web** (Edge, Chrome o Firefox) para visualizar e imprimir las hojas A4 generadas.

### En el router MikroTik (RouterOS)
1. **Servicio API habilitado** en el puerto `8728` (`/ip service enable api`), accesible desde la interfaz de administración.
2. **Servidor Hotspot configurado** (por defecto `hotspot1`) y perfiles de usuario creados (ej. `1 Hora`, `2 Horas`).
3. **Usuario administrador** con permisos de API para gestionar usuarios del Hotspot, sesiones activas, colas simples (*Simple Queues*) y tareas programadas (*Scheduler*).

---

## Guía rápida de uso

1. **Descarga y ejecuta** `JandUP_Tickets.exe` dentro de una carpeta propia.
2. **Conecta tu MikroTik:** en la barra superior ingresa la **IP**, **Puerto API** (`8728`), **Usuario** y **Clave**, y presiona **`Probar y Guardar`**.
3. **Configura los datos de impresión:** ve a `Configuración` → `Datos del cliente y portal...` para ingresar tu número de WhatsApp y el dominio de tu portal cautivo.
4. **Sincroniza códigos previos (si ya tenías tickets en el router):** en la pestaña *Generar e Imprimir (Lotes)* pulsa **`Marcar actuales del router como ya impresos`**.
5. **Genera un lote nuevo:** selecciona el **Plan**, la **Cantidad**, el **Prefijo** y los **Dígitos**, luego haz clic en **`+ Generar y agregar a Pendientes`**.
6. **Imprime en A4:** elige el tamaño de hoja A4 y pulsa **`Paso 2: Imprimir TODOS los pendientes (A4)`**. Se abrirá la vista lista para imprimir en tu navegador; al finalizar, confirma para marcarlos como **Impresos**.
7. **Supervisa o valida en cualquier momento:**
   - Usa la barra **Verificador de Tickets** para consultar el estado exacto de un PIN entregado a un cliente.
   - Usa la pestaña **Monitor y Control en Vivo** para ver quién consume ancho de banda y desconectar, bloquear o eliminar códigos.

---

## Archivos creados automáticamente por el ejecutable

Al ejecutarse, `JandUP_Tickets.exe` crea y actualiza localmente en su misma carpeta:

- `config.json` — parámetros de conexión, prefijo, diseño A4, dominio del portal y WhatsApp del cliente.
- `print_state.json` — control de cola de pendientes, registro de tickets impresos e historial para el verificador.
- `tickets_a4.html` — última hoja A4 generada lista para impresión.

*(El contador de licencia local se almacena de forma protegida en `%LOCALAPPDATA%\JandUP_Tickets\`.)*

---

## Licencia y soporte

- La aplicación incluye un paquete inicial de **1,500 tickets generables**.
- Puedes consultar tu **ID de instalación**, el contador actual o ingresar una clave de renovación/ampliación (por paquetes adicionales o licencia **ILIMITADA**) desde el menú `Configuración` → `Licencia y contador de tickets...` o haciendo clic en el indicador superior derecho.

Para soporte técnico, implementación de portales cautivos MikroTik o renovación de licencias:

- **Web:** [https://jandup.com](https://jandup.com)
- **WhatsApp:** `+51 947 048 346`

---

<p align="center">
  Desarrollado por <strong>JandUP Network</strong>
</p>
