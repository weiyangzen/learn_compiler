# Research: sources/linux/drivers/media/usb/pwc/pwc-dec23.c

## Purpose
This file implements decompression for PWC codec version 2 and 3 compressed frame data into planar YUV420.

## Important APIs/data structures
The public functions are `pwc_dec23_init()` and `pwc_dec23_decompress()`. `struct pwc_dec23_private` stores generated lookup tables, bitstream reservoir state, temporary block colors, scaling fields, and a mutex. Static tables and helpers include `hash_table_ops`, `MulIdx`, `pwc_crop_table`, ROM-table expansion via `build_table_color()`, and 4x4 block output helpers.

## Control flow
`pwc_dec23_init()` checks whether the compression command changed, derives bit depth and ROM version from `cmd[2]`, expands Kiara or Timon ROM tables into decoder lookup tables, builds clamp and subblock tables, and caches the command. `pwc_dec23_decompress()` locks decoder state, divides the frame into 4-line bands, and calls `DecompressBand23()` for each band. Each band decodes Y blocks first, then U and V blocks, using bit-reservoir macros and `decode_block()` to reconstruct 4x4 blocks.

## Dependencies
The file depends on Kiara and Timon ROM tables from `pwc-kiara.c` and `pwc-timon.c`, device-family macros from `pwc.h`, and `struct pwc_dec23_private` from `pwc-dec23.h`.

## Integration points
`pwc-ctrl.c` initializes this decoder when Timon or Kiara compressed YUV mode is selected. `pwc-uncompress.c` calls `pwc_dec23_decompress()` during vb2 buffer finish for compressed codec2/3 YUV output.

## Risks
The decoder is table-heavy and bitstream-sensitive; command parsing, ROM version selection, and band length must match the mode table exactly. The static clamp table is global while decoder state is per-device. The decompressor assumes valid compressed input sizes and band layout from the USB capture path.

## Test/build signals
Build signals include successful links to `KiaraRomTable`, `TimonRomTable`, and the decoder private structure. Runtime signals include correct YUV420 output for compressed Timon/Kiara modes, no buffer overrun under multiple frame sizes, and stable behavior when switching compression modes.
