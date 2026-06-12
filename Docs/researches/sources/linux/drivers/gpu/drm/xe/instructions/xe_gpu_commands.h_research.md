# Research: sources/linux/drivers/gpu/drm/xe/instructions/xe_gpu_commands.h

## Purpose
This header defines GPU blitter command encodings and field masks for Xe copy, color fill, and compression-control surface operations.

## Important APIs/data structures
- `XY_CTRL_SURF_COPY_BLT` and related fields define control-surface copy commands, source/destination access type shifts, CCS size masks, and MOCS fields.
- `XY_FAST_COLOR_BLT_CMD` and `XY_FAST_COPY_BLT_CMD` define fast color and copy blit command headers.
- Constants cover depth, dword counts, memory type shifts, tile4 source/destination flags, pitch masks, and Xe2-specific MOCS/CCS masks.
- `NUM_CCS_BYTES_PER_BLOCK` and `NUM_BYTES_PER_CCS_BYTE(_xe)` describe compression metadata sizing.

## Control flow
There is no executable flow. Blitter emitters use these macros to assemble command dwords for the GPU command streamer.

## Dependencies
It includes `regs/xe_reg_defs.h` for bitfield helper macros such as masks and shifts.

## Integration points
Copy engines, migration paths, clears, and compression metadata operations use these command definitions to emit BLT commands.

## Risks
The file mixes platform-era fields, including Xe2-specific masks. Callers must choose the right mask for the target platform. Incorrect pitch, MOCS, memory type, or CCS size encoding can cause data corruption.

## Test/build signals
Build signal is successful compilation of blitter command emitters. Runtime signals include correct copies/fills, valid CCS metadata handling, and blitter tests passing on both pre-Xe2 and Xe2 platforms.
