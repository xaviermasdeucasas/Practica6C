# Práctica 6C: Buses de comunicación II - Bus I2C (Pantalla OLED y Sensores)

Este repositorio contiene la resolución y documentación de la **Práctica 6C** de la asignatura. El objetivo principal es la implementación, configuración y análisis del protocolo de comunicación serie **I2C (Inter-Integrated Circuit)** utilizando un microcontrolador **ESP32**.

## 🛠️ Descripción del Proyecto

El sistema está diseñado para actuar como una estación de monitorización local en tiempo real. El ESP32 actúa como maestro en el bus I2C, encargándose de interrogar periódicamente a los periféricos esclavos conectados (como sensores de temperatura/humedad) para procesar sus lecturas y formatear la salida de datos de forma visual en una pantalla OLED (generalmente basada en el controlador SSD1306).

### Características del Bus I2C
A diferencia del bus SPI utilizado en las prácticas anteriores, el protocolo I2C destaca por su alta eficiencia en el uso de pines de entrada/salida. Permite conectar decenas de dispositivos esclavos compartiendo únicamente **dos líneas de comunicación**:
* **SDA (Serial Data):** Línea bidireccional para la transmisión de datos.
* **SCL (Serial Clock):** Línea de reloj generada por el maestro para sincronizar la transferencia.

La identificación de cada periférico en el bus común no se realiza mediante cables físicos (como el Chip Select de SPI), sino mediante una **dirección de hardware única de 7 bits** asignada a cada dispositivo (por ejemplo, `0x3C` para la pantalla OLED).

## 🔌 Conexión de Pines (Pinout)

Todos los periféricos esclavos de esta práctica se conectan **en paralelo** a las mismas líneas I2C nativas del ESP32.

| Componente / Módulo | Pin del Periférico | Pin del ESP32 | Tipo de Línea |
| :--- | :--- | :--- | :--- |
| **Línea de Datos (Común)** | SDA | **GPIO 21** | Datos bidireccionales del bus |
| **Línea de Reloj (Común)** | SCL | **GPIO 22** | Reloj de sincronización |
| **Alimentación** | VCC / VDD | 3V3 o 5V (según módulo) | Alimentación eléctrica |
| **Alimentación** | GND | GND | Tierra de referencia común |

## 💻 Configuración de PlatformIO (`platformio.ini`)

El entorno de desarrollo utilizado es **PlatformIO** sobre Visual Studio Code. A continuación se detalla el archivo de configuración con las librerías necesarias fijadas para la compilación del firmware (por ejemplo, las librerías de Adafruit para el manejo de pantallas OLED SSD1306 y sensores):

```ini
[env:esp32dev]
platform = espressif32
board = esp32dev
framework = arduino
monitor_speed = 115200
lib_deps = 
    adafruit/Adafruit SSD1306 @ ^2.5.13
    adafruit/Adafruit GFX Library @ ^1.11.11