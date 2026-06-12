# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mmio.c

## Purpose
This file implements the mt76 memory-mapped I/O bus backend. It provides register read/write/rmw/copy operations, register-pair helpers, IRQ-mask maintenance, and MMIO bus initialization.

## Important APIs/Data Structures
- `mt76_mmio_rr()`, `mt76_mmio_wr()`, and `mt76_mmio_rmw()` are the core register accessors.
- `mt76_mmio_write_copy()` and `mt76_mmio_read_copy()` transfer unaligned byte buffers as little-endian 32-bit MMIO words.
- `mt76_mmio_wr_rp()` and `mt76_mmio_rd_rp()` apply arrays of `struct mt76_reg_pair`.
- `mt76_set_irq_mask()` updates `dev->mmio.irqmask` under `irq_lock` and writes either WED or device interrupt mask state.
- `mt76_mmio_init()` installs `struct mt76_bus_ops` with type `MT76_BUS_MMIO`.

## Control Flow
Bus-specific probe code maps registers, calls `mt76_mmio_init()`, then chip drivers call common `mt76_rr()`/`mt76_wr()` macros through the installed bus ops. IRQ mask updates are serialized by spinlock and optionally routed through the WED device when active.

## Dependencies
The file depends on Linux `readl()`/`writel()`, unaligned endian helpers, mt76 tracepoints, DMA queue headers, spinlocks, and optional MediaTek WED integration.

## Integration Points
Chip-specific register remappers can wrap these bus ops, as mt7603 does in `init.c`, while still delegating final low-level access to the original MMIO backend. Interrupt handlers and DMA setup use `mt76_set_irq_mask()`.

## Risks
All register offsets are trusted by callers. Incorrect remapping or copy lengths can access the wrong MMIO window. IRQ-mask races are mitigated by `irq_lock`, but callers must still avoid enabling interrupts before queues and state are initialized.

## Test/Build Signals
Build signals include successful compilation of MMIO chip drivers. Runtime signals include traceable register accesses, interrupt masks matching expected bits, working WED/non-WED IRQ masking, and stable register-pair reads/writes during firmware or hardware initialization.
