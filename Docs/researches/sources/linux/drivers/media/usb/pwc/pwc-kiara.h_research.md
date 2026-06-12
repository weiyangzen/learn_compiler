# Research: sources/linux/drivers/media/usb/pwc/pwc-kiara.h

## Purpose
This header declares Kiara-family PWC mode table types and exported table symbols.

## Important APIs/data structures
It defines `PWC_FPS_MAX_KIARA` as `6` and `struct Kiara_table_entry` with alternate interface, packet size, band length, and 12-byte mode command. It declares `Kiara_table`, `KiaraRomTable`, and `Kiara_fps_vector`.

## Control flow
There is no local flow. Consumers index the declared tables during mode selection and decompressor initialization.

## Dependencies
The header includes `pwc.h` for shared PWC constants such as `PSZ_MAX`.

## Integration points
`pwc-ctrl.c` uses the mode table and FPS vector, while `pwc-dec23.c` uses the ROM table for codec3 table generation.

## Risks
The declared table dimensions must match definitions in `pwc-kiara.c` and indexing logic in consumers. Changing `PWC_FPS_MAX_KIARA` requires coordinated table and loop updates.

## Test/build signals
Compile and link success verify table dimensions and symbols. Runtime validation is Kiara camera mode negotiation and compressed-frame decompression.
