# Research: sources/linux/drivers/media/usb/gspca/stv06xx/stv06xx_st6422.h

## Purpose
`stv06xx_st6422.h` declares the ST6422 integrated-sensor callbacks and defines the ST6422 sensor descriptor for the STV06xx bridge module.

## Important APIs and Data Structures
The descriptor `stv06xx_sensor_st6422` has name `ST6422`, no I2C metadata, packet-size bounds `{300, 847}`, and callback pointers for init, control initialization, probe, start, and stop. It intentionally has no dump callback.

## Control Flow
No standalone flow exists. The bridge core selects this descriptor first during sensor probing, and the implementation callbacks run when `sd->bridge` indicates ST6422 hardware.

## Dependencies
It includes `stv06xx_sensor.h` for descriptor types and `struct sd`.

## Integration Points
`stv06xx.c` references `stv06xx_sensor_st6422` through the extern declaration in `stv06xx_sensor.h`. `stv06xx_st6422.c` includes this header for the descriptor and prototypes.

## Risks
The descriptor is defined in a header, so it must be included by only one compiled source file. Packet-size arrays must remain aligned with the two ST6422 modes. Because no I2C metadata is set, common I2C helpers must not be used for this descriptor.

## Test and Build Signals
Build signals are no duplicate descriptor definitions and successful callback linkage. Runtime signals are ST6422 probe success only for ST6422 bridge IDs and correct packet-size negotiation for both modes.
