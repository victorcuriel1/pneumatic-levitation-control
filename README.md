# Control de levitación neumática

> Control digital de la altura de una pelota suspendida por un flujo de aire dentro de un tubo.

| Materia o contexto | Año | Equipo | Plataforma |
|---|---|---|---|
| Sistemas de Control Digital | 2025 | 2 personas | ESP32 |

<p align="center">
  <img src="media/image-01.jpg" alt="Montaje del sistema de levitación neumática" width="300">
</p>

## Descripción

El sistema regula la altura de una pelota de ping-pong dentro de un tubo vertical de 70 cm mediante la velocidad de un ventilador. Un sensor láser mide la posición y un ESP32 ejecuta el controlador PID digital.

El trabajo abarca la identificación experimental de la planta, el diseño y la simulación del controlador, y su validación sobre el sistema físico.

## Características principales

- Identificación de la planta a partir de la respuesta al escalón.
- Sintonización por Ziegler-Nichols y ajuste experimental.
- PID discreto con período de muestreo de 20 ms y derivada filtrada.
- Anti-windup por integración condicional.
- Ajuste de ganancias y referencia en tiempo real por puerto serie.

## Arquitectura

```mermaid
flowchart LR
    REF[Altura de referencia] --> PID[PID en ESP32]
    PID -->|PWM| DRV[Driver L298N]
    DRV --> FAN[Ventilador 24 V]
    FAN --> BALL[Pelota]
    BALL --> TOF[Sensor VL53L0X]
    TOF -->|I2C| PID
```

## Tecnologías

| Área | Herramientas |
|---|---|
| Firmware | C++, Arduino |
| Modelado y simulación | MATLAB, Simulink |
| Hardware | ESP32, VL53L0X, L298N, ventilador de 24 V, piezas impresas en 3D |

## Estructura del repositorio

```text
pneumatic-levitation-control/
├── esp32_main.ino          Controlador PID
├── docs/Project_Report.pdf
└── media/
```

## Puesta en marcha

1. Instalar la librería `VL53L0X` en el Arduino IDE.
2. Cargar `esp32_main.ino` al ESP32.
3. Abrir el monitor serie a 115200 baudios y enviar los comandos:

| Comando | Acción |
|---|---|
| `r 30` | Fijar la altura de referencia en 30 cm |
| `p`, `i`, `d` + valor | Modificar las ganancias del PID |
| `t 20` | Fijar el período de muestreo en ms |

## Resultados

- Seguimiento estable de referencias de 20, 30 y 40 cm en el sistema físico.
- En simulación, el tiempo de subida pasó de 5,22 s a 0,857 s con el controlador PID.
- El anti-windup evitó que la pelota superara en exceso la altura de referencia.

<p align="center">
  <img src="media/respuesta-30cm.jpg" alt="Respuesta medida y simulada para una referencia de 30 cm" width="480">
</p>

## Documentación

- [Informe completo del proyecto (PDF)](docs/Project_Report.pdf)
- [Video del sistema en funcionamiento](media/video-01.mp4)

## Autores

- Victor Gabriel Curiel Gonzalez
- Ximena Lujan Quenhan Riveros

Ingeniería Mecatrónica, Facultad de Ingeniería, Universidad Nacional de Asunción (FIUNA).

## Licencia

Distribuido bajo la licencia [MIT](LICENSE).
