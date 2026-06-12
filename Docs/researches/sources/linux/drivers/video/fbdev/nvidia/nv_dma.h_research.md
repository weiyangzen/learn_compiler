# Research: sources/linux/drivers/video/fbdev/nvidia/nv_dma.h

## Purpose
`nv_dma.h` defines the DMA method offsets, bitfield labels, format values, and object register constants used by `nv_accel.c` to construct NVIDIA 2D acceleration command streams.

## Important APIs/Data Structures
The file is macro-only. It defines method groups for surface setup, ROP, pattern, clipping, lines, blits, solid rectangles, monochrome/two-color expansion, and stretch blits. Representative constants include `SURFACE_FORMAT`, `SURFACE_PITCH`, `ROP_SET`, `CLIP_POINT`, `BLIT_POINT_SRC`, `RECT_SOLID_COLOR`, `RECT_SOLID_RECTS(i)`, and `RECT_EXPAND_TWO_COLOR_DATA(i)`.

## Control Flow
There is no executable control flow. Runtime control is external: acceleration code emits these method tags through `NVDmaStart()` and follows them with data dwords using `NVDmaNext()`.

## Dependencies
This header assumes the bitfield notation used by companion helper macros in `nv_type.h`, although many field labels are documentation-style masks rather than directly expanded in this file. It is consumed by `nv_accel.c` and included by `nvidia.c`.

## Integration Points
The definitions form the contract between fbdev drawing operations and the hardware command objects initialized in `NVResetGraphics()`/`NVLoadStateExt()`. Any change here directly affects DMA commands sent to PFIFO/PGRAPH.

## Risks
Incorrect offsets or format constants would cause GPU command corruption, rendering failures, or lockups. The file contains a duplicate `STRETCH_BLIT_CLIP_POINT` define, which is harmless if values match but is a maintenance hazard. Many constants are opaque hardware values with little type checking.

## Test/Build Signals
Build validation is limited to macro expansion in consumers. Runtime validation comes from accelerated fill/copy/imageblit correctness and absence of DMA/PGRAPH lockup logs. Because this file has no standalone code, meaningful tests are integration tests through `nv_accel.c`.
