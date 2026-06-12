# Research: sources/linux/drivers/media/usb/gspca/stv06xx/stv06xx_hdcs.h

## Purpose
`stv06xx_hdcs.h` defines register maps, constants, initialization tables, and sensor descriptors for HDCS-1000/1100 and HDCS-1020 sensors used with STV06xx bridges.

## Important APIs and Data Structures
The header defines HDCS register address macros, variant selectors `HDCS_REG_CONFIG` and `HDCS_REG_CONTROL`, default dimensions, timing constants, run/sleep bits, default exposure/gain values, and prototypes for the HDCS implementation. It also defines `stv06xx_sensor_hdcs1x00` and `stv06xx_sensor_hdcs1020`, including I2C address, I2C length, packet-size constraints, and callback function pointers. `stv_bridge_init` and `stv_sensor_init` are static init tables consumed by `stv06xx_hdcs.c`.

## Control Flow
There is no standalone execution. The descriptors are selected by the bridge probe path, and the init tables are iterated by `hdcs_init`.

## Dependencies
The header includes `stv06xx_sensor.h`, which supplies `struct sd`, `struct stv06xx_sensor`, bridge helpers, and the `IS_1020` macro.

## Integration Points
`stv06xx.c` references the exported descriptor symbols declared through `stv06xx_sensor.h`. `stv06xx_hdcs.c` includes this header to obtain register definitions, descriptors, and init tables.

## Risks
The header defines non-static `const struct stv06xx_sensor` objects, so it must be included in only one translation unit that emits the definitions. Packet-size arrays contain only the first mode value, matching one-mode HDCS sensors. Register addresses are shifted left because bit 0 represents read/write state; callers must not double-shift them.

## Test and Build Signals
Build signals are no duplicate-symbol errors and successful callback linkage. Runtime signals are proper descriptor selection, correct I2C address/length use, packet-size negotiation at 847 bytes, and successful bridge/sensor init table replay.
