# Research: sources/linux/drivers/media/usb/gspca/stv06xx/stv06xx_sensor.h

## Purpose
`stv06xx_sensor.h` defines the sensor abstraction used by the STV06xx bridge driver and declares all supported sensor descriptors.

## Important APIs and Data Structures
The central type is `struct stv06xx_sensor`, containing a name, I2C address/flush/word-length metadata, per-mode minimum and maximum ISO packet sizes, and callbacks for probe, init, controls, raw sensor read/write hooks, start, stop, and dump. `IS_1020(sd)` identifies the HDCS-1020 descriptor. Extern declarations cover VV6410, HDCS-1x00, HDCS-1020, PB0100, and ST6422.

## Control Flow
The header contains no runtime flow. `stv06xx.c` iterates over the declared descriptors, and each descriptor's callbacks implement sensor-specific behavior.

## Dependencies
It includes `stv06xx.h`, so it depends on `struct sd`, bridge constants, and bridge helper prototypes.

## Integration Points
All STV06xx sensor implementation headers include this file. `stv06xx.c` uses the descriptor contract to remain mostly sensor-agnostic during init, control setup, start/stop, and packet-size negotiation.

## Risks
The optional `read_sensor` and `write_sensor` callback members are not used by every implementation; common helpers mostly handle I2C. Packet-size arrays are fixed length four and rely on sensor mode indexes matching gspca `curr_mode`. `IS_1020` compares descriptor addresses, so duplicate descriptor definitions would break variant detection.

## Test and Build Signals
Build validation should ensure all extern descriptors are defined by linked objects. Runtime validation is successful probe dispatch, correct packet-size lookup for each current mode, and safe callback invocation for sensors that omit optional hooks.
