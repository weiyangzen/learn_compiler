# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/regs.h

## Purpose
Provides named PGRAPH register offsets and bit definitions for NV03 through NV50-era graphics-engine code.

## Important APIs/Data Structures
The file is macro-only. It defines interrupt, status, context-control, trapped-method, FIFO, tile, zcomp, DMA, debug, and clip register constants such as `NV03_PGRAPH_INTR`, `NV04_PGRAPH_TRAPPED_ADDR`, `NV20_PGRAPH_TILE(i)`, and `NV40_PGRAPH_CTXCTL_CUR`.

## Control Flow
No executable control flow exists. GR implementation files use these macros in init, interrupt, context switch, and tile update paths.

## Dependencies
The header has include guards and no external includes. It is consumed by NV04, NV10, NV20, NV30, NV40, and wrapper files.

## Integration Points
Provides the shared naming layer that keeps register programming consistent across generation-specific files.

## Risks
Wrong offsets or bit definitions directly affect hardware programming. Some macros encode generation-specific address reuse, so accidental cross-generation use is a risk.

## Test/Build Signals
Build signal is successful macro expansion in dependent files. Runtime signals include correct interrupt decoding, tile programming, and context-control behavior.
