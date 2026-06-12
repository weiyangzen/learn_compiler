# Research: sources/linux/drivers/media/usb/gspca/stv06xx/stv06xx_pb0100.h

## Purpose
`stv06xx_pb0100.h` provides PB-0100 mode flags, sensor register definitions, function prototypes, and the `stv06xx_sensor_pb0100` descriptor.

## Important APIs and Data Structures
The header defines mode-private flags `PB0100_CROP_TO_VGA` and `PB0100_SUBSAMPLE`, a broad PB-0100 register map from identification through ADC and exposure/gain registers, prototypes for lifecycle and control functions, and the descriptor with name, I2C address `0xba`, flush value `1`, two-byte I2C words, packet-size bounds, and callback pointers.

## Control Flow
No code executes in the header. The bridge core uses the descriptor during sensor probe and lifecycle dispatch, while the implementation uses the register constants for all sensor transactions.

## Dependencies
It includes `stv06xx_sensor.h`, which supplies the common descriptor type and bridge context.

## Integration Points
`stv06xx_sensor.h` declares `extern const struct stv06xx_sensor stv06xx_sensor_pb0100`, and this header provides the definition for the implementation translation unit. The Makefile links `stv06xx_pb0100.o` into the bridge module.

## Risks
The header emits a non-static descriptor definition, so it must not be included by multiple C files that compile independently. Packet-size arrays have two populated modes and must stay aligned with `pb0100_mode`. Register names include reserved fields used by initialization, so accidental cleanup can remove required magic writes.

## Test and Build Signals
Build signals are successful descriptor linkage and no duplicate definitions. Runtime signals are correct I2C word writes, mode-to-packet-size alignment, and successful PB0100 probe/init/start callbacks.
