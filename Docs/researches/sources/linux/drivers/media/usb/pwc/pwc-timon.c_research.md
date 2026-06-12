# Research: sources/linux/drivers/media/usb/pwc/pwc-timon.c

## Purpose
This file provides static mode and ROM tables for Timon-family PWC cameras such as 675/680/690-generation devices.

## Important APIs/data structures
It defines `Timon_fps_vector`, `Timon_table[PSZ_MAX][PWC_FPS_MAX_TIMON][4]`, and `TimonRomTable[16][2][16][8]`. `Timon_table` entries carry alternate interface, packet size, compressed band length, and 13-byte camera mode command data.

## Control flow
There is no executable flow in this file. `pwc-ctrl.c` indexes mode entries during Timon mode selection, and `pwc-dec23.c` indexes ROM entries during codec2 decompressor table construction.

## Dependencies
The file includes `pwc-timon.h`, which in turn includes `pwc.h` for shared constants and the table-entry declaration.

## Integration points
`set_video_mode_Timon()` uses `Timon_table` and `Timon_fps_vector`; `pwc_get_fps_Timon()` enumerates supported frame intervals; `pwc_dec23_init()` uses `TimonRomTable` when the device is not codec3.

## Risks
Table dimensions and command bytes are hardware contracts. Wrong alternate or packet-size information can cause USB setup failures, while wrong band lengths or ROM values can corrupt decompression.

## Test/build signals
Build signals are successful symbol resolution for Timon tables. Runtime signals include valid mode negotiation for Timon devices, compression fallback behavior, and correct YUV output from codec2 compressed streams.
