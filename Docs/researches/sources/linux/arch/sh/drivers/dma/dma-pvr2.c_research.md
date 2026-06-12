# Research: sources/linux/arch/sh/drivers/dma/dma-pvr2.c

## Purpose
DMA-engine implementation file at `sources/linux/arch/sh/drivers/dma/dma-pvr2.c`. It binds specific SH DMA hardware or bridge logic to the common DMA API.

## Important APIs/Data Structures
- Functions or entry points: `pvr2_dma_interrupt`, `pvr2_request_dma`, `pvr2_get_dma_residue`, `pvr2_xfer_dma`, `pvr2_dma_init`, `pvr2_dma_exit`.
- Data structures: `dma_ops`, `dma_info`.

## Control Flow
Initialization is anchored by initcall hooks such as `pvr2_dma_init`. Within the file, the main callable steps revolve around `pvr2_dma_interrupt`, `pvr2_request_dma`, `pvr2_get_dma_residue`, `pvr2_xfer_dma`, `pvr2_dma_init`, `pvr2_dma_exit`, with early setup registering devices, IRQ paths, or helper tables before generic subsystems probe.

## Dependencies
- Included headers: `<linux/init.h>`, `<linux/kernel.h>`, `<linux/module.h>`, `<linux/interrupt.h>`, `<mach/sysasic.h>`, `<mach/dma.h>`, `<asm/dma.h>`, `<asm/io.h>`.
- Observed subsystem dependencies: `MMIO register access`, `IRQ core APIs`, `DMA subsystem types`.

## Integration Points
- Sits between SH board code or platform setup and the DMA clients that request channels through the architecture DMA API.
- Call-level integration is visible through symbols such as `pvr2_dma_interrupt`, `pvr2_request_dma`, `pvr2_get_dma_residue`, `pvr2_xfer_dma`, `pvr2_dma_init`, ....

## Risks
- Direct register programming makes ordering, address constants, and bit definitions critical; a single wrong value can break board bring-up or hang the bus.
- IRQ setup bugs tend to manifest as lost interrupts, interrupt storms, or wakeup failures, and they are hard to isolate once the wrong mapping is installed.
- DMA paths are concurrency-sensitive: stale residue tracking, ownership bugs, or bad address programming can corrupt memory outside the requesting device.

## Test/Build Signals
- Initcall presence (`pvr2_dma_init`) means boot logs and successful subsystem registration are the first runtime checks.
- The source emits `printk`/`pr_*` diagnostics, so boot logs can confirm whether its setup path ran and whether controller state looked sane.
