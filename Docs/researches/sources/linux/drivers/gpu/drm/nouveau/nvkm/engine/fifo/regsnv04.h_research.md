# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/fifo/regsnv04.h

## Purpose
Provides register and bitfield constants for NV03/NV04-era PFIFO hardware and adjacent NV40/NV50 compatibility definitions. It replaces raw numeric literals in older FIFO implementations with named PFIFO register macros.

## Important APIs/Data Structures
The file is a macro-only header. It defines PFIFO control registers such as `NV04_PFIFO_DELAY_0`, `NV04_PFIFO_DMA_TIMESLICE`, `NV03_PFIFO_INTR_0`, `NV03_PFIFO_INTR_EN_0`, RAMHT/RAMFC/RAMRO registers, cache push/pull registers, DMA PUT/GET/state registers, and cache method/data address macros. It also defines interrupt bits, DMA fetch trigger/size/max-request values, endian flags, CHID masks, and NV50 context-table fields.

## Control Flow
There is no runtime control flow. Consumers include the header and use constants when programming PFIFO registers or describing RAMFC save/restore layouts.

## Dependencies
No external headers are included. The dependency direction is outward: NV17/NV40-style FIFO code depends on this header for register names and fetch configuration values.

## Integration Points
RAMFC layout tables in `nv17.c` and `nv40.c` use these macros to map RAMFC offsets to live PFIFO registers. FIFO init code uses the RAMHT/RAMRO/RAMFC, interrupt, and cache enable definitions. The NV50 context-table macros document early G80 context table layout for later code.

## Risks
Incorrect constants cause silent hardware misprogramming rather than compile-time errors. Some definitions are generation-overlapping, so consumers must choose the correct mask or register for the chipset. The header includes many old aliases where the same numeric address has different semantic names on different generations.

## Test/Build Signals
Build signals are include success and use by older FIFO files. Runtime validation is indirect: PFIFO init, interrupt handling, DMA fetch, RAMFC save/restore, and method dispatch must operate correctly on NV04/NV10/NV17/NV40-era hardware.
