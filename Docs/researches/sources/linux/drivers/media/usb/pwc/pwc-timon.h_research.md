# Research: sources/linux/drivers/media/usb/pwc/pwc-timon.h

## Purpose
This header declares Timon-family mode table types and exported table symbols.

## Important APIs/data structures
It defines `PWC_FPS_MAX_TIMON` as `6` and `struct Timon_table_entry` with alternate interface, packet size, band length, and 13-byte mode command. It declares `Timon_table`, `TimonRomTable`, and `Timon_fps_vector`.

## Control flow
There is no executable flow. Consumers use the declarations to select USB/video modes and initialize decompression tables.

## Dependencies
It includes `pwc.h` for shared PWC constants such as `PSZ_MAX`.

## Integration points
`pwc-ctrl.c` uses Timon mode data for codec2 camera setup. `pwc-dec23.c` uses Timon ROM data to build codec2 decompression lookup tables.

## Risks
The header dimensions must remain synchronized with `pwc-timon.c` and loops over frame-rate slots. Command length differences from Kiara are important: Timon mode commands are 13 bytes.

## Test/build signals
Successful compilation and linking verify declarations. Runtime validation is successful Timon mode setup and compressed-frame decompression.
