# Research: sources/linux/drivers/media/usb/gspca/stv06xx/stv06xx.h

## Purpose
`stv06xx.h` defines the common bridge register constants, I2C transport constants, bridge IDs, and private device structure used by the STV06xx gspca bridge and sensor implementations.

## Important APIs and Data Structures
`struct sd` embeds `struct gspca_dev`, points to the active `stv06xx_sensor`, stores sensor-private data, tracks ST6422 line bytes to skip, and records bridge type. Register macros cover bridge I2C control, ISO enable/packet size, scan rate, LED control, STV0600 emulation, reset, X/Y controls, and timeout values. I2C buffer sizing constants define byte/word batching for sensor transactions.

Function prototypes expose bridge reads/writes and sensor byte/word/single-value reads and writes to sensor implementation files.

## Control Flow
The header has no executable flow. It defines the shared contract used by `stv06xx.c` and the sensor files during probe, init, streaming, control handling, and packet parsing.

## Dependencies
It includes `linux/slab.h` and `gspca.h`. The `struct stv06xx_sensor` type is referenced by pointer before its full definition is included via `stv06xx_sensor.h`.

## Integration Points
Every STV06xx source file includes this header directly or through `stv06xx_sensor.h`. Bridge constants are used in core register helpers and sensor-specific init/start paths. Bridge IDs are populated from USB `driver_info` and checked by sensor probes such as ST6422 and HDCS.

## Risks
The shared `sensor_priv` pointer has no type safety; each active sensor must know what it owns. `to_skip` is ST6422-specific state in the common structure, so packet parsing has a sensor-specific branch in the bridge core. Register constants are hardware-specific magic values with no runtime verification.

## Test and Build Signals
Build signals are successful compilation of all STV06xx objects against this shared structure and prototypes. Runtime signals are correct bridge ID dispatch, valid register I/O, correct sensor I2C batching, and no `sensor_priv` lifetime errors.
