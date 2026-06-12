# Research: sources/linux/drivers/media/usb/pwc/pwc-kiara.c

## Purpose
This file provides static mode and ROM tables for Kiara-family PWC cameras such as 730/740/750-generation devices.

## Important APIs/data structures
It defines `Kiara_fps_vector`, `Kiara_table[PSZ_MAX][PWC_FPS_MAX_KIARA][4]`, and `KiaraRomTable[8][2][16][8]`. `Kiara_table` entries contain USB alternate setting, packet size, compressed band length, and 12-byte camera mode command data.

## Control flow
There is no executable control flow. Runtime selection occurs in `pwc-ctrl.c`, which indexes the tables by size, frame-rate slot, and compression level. Decoder table generation in `pwc-dec23.c` indexes `KiaraRomTable` by command-derived version and pass.

## Dependencies
The file includes `pwc-kiara.h`, which depends on `pwc.h` for size constants and `struct Kiara_table_entry`.

## Integration points
`set_video_mode_Kiara()` uses `Kiara_table` and `Kiara_fps_vector` for mode negotiation. `pwc_dec23_init()` uses `KiaraRomTable` to generate decompression lookup tables for codec3 compressed streams.

## Risks
Table correctness is critical: alternate settings, band lengths, and command bytes must match hardware behavior. A wrong band length can corrupt decompression or frame sizing; a wrong alternate can cause USB bandwidth or packet-size failures.

## Test/build signals
Build signals are successful symbol resolution for Kiara tables. Runtime signals include successful format and frame-rate negotiation on Kiara devices, proper fallback among compression levels, and valid YUV output when compressed modes use `KiaraRomTable`.
