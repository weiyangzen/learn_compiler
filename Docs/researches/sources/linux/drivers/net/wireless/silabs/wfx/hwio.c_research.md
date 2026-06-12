# Research: sources/linux/drivers/net/wireless/silabs/wfx/hwio.c

## Purpose
`hwio.c` implements transport-neutral low-level register, queue, SRAM, AHB, and indirect I/O helpers for WFX.

## Important APIs/Data Structures
Public APIs include `wfx_data_read/write()`, SRAM/AHB buffer and register read/write helpers, CONFIG and CONTROL register helpers, bit-update helpers, and IGPR read/write. Internal helpers wrap 32-bit direct register access and indirect read/write with prefetch control.

## Control Flow
Direct operations allocate little-endian bounce words, lock the bus, invoke bus ops, trace IO, and unlock. Indirect reads program `BASE_ADDR`, set the correct prefetch bit, poll for completion, then read the data port. Data queue access uses `WFX_REG_IN_OUT_QUEUE` and transport alignment supplied by bus ops.

## Dependencies
It depends on `wfx_hwbus_ops`, register constants from `bus.h`, bit definitions in `hwio.h`, tracing, allocation, alignment, and delay APIs.

## Integration Points
All firmware boot, BH data transfer, HIF message movement, and register diagnostics pass through this layer.

## Risks
Buffers used for bus DMA must be suitably allocated and aligned. Indirect access length must stay below the HIF buffer size. Locking must cover multi-step indirect sequences or concurrent operations can corrupt `BASE_ADDR`/CONFIG state.

## Test/Build Signals
Signals include successful CONFIG/CONTROL traces during probe, firmware SRAM upload, HIF queue reads/writes, no unaligned-buffer warnings, and no bus communication errors.
