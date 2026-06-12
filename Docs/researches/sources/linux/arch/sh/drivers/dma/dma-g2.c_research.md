# Research: sources/linux/arch/sh/drivers/dma/dma-g2.c

## Purpose
DMA-engine implementation file at `sources/linux/arch/sh/drivers/dma/dma-g2.c`. It binds specific SH DMA hardware or bridge logic to the common DMA API.

## Important APIs/Data Structures
- Functions or entry points: `g2_dma_interrupt`, `g2_enable_dma`, `g2_disable_dma`, `g2_xfer_dma`, `g2_get_residue`, `g2_dma_init`, `g2_dma_exit`.
- Data structures: `g2_channel`, `g2_status`, `g2_dma_info`, `dma_ops`, `dma_info`.
- Key macros or constants: `g2_bytes_remaining(i)`.

## Control Flow
Initialization is anchored by initcall hooks such as `g2_dma_init`. Within the file, the main callable steps revolve around `g2_dma_interrupt`, `g2_enable_dma`, `g2_disable_dma`, `g2_xfer_dma`, `g2_get_residue`, `g2_dma_init`, ..., with early setup registering devices, IRQ paths, or helper tables before generic subsystems probe.

## Dependencies
- Included headers: `<linux/init.h>`, `<linux/kernel.h>`, `<linux/module.h>`, `<linux/interrupt.h>`, `<asm/cacheflush.h>`, `<mach/sysasic.h>`, `<mach/dma.h>`, `<asm/dma.h>`.
- Observed subsystem dependencies: `IRQ core APIs`, `DMA subsystem types`.

## Integration Points
- Sits between SH board code or platform setup and the DMA clients that request channels through the architecture DMA API.
- Call-level integration is visible through symbols such as `g2_dma_interrupt`, `g2_enable_dma`, `g2_disable_dma`, `g2_xfer_dma`, `g2_get_residue`, ....

## Risks
- IRQ setup bugs tend to manifest as lost interrupts, interrupt storms, or wakeup failures, and they are hard to isolate once the wrong mapping is installed.
- DMA paths are concurrency-sensitive: stale residue tracking, ownership bugs, or bad address programming can corrupt memory outside the requesting device.

## Test/Build Signals
- Initcall presence (`g2_dma_init`) means boot logs and successful subsystem registration are the first runtime checks.
- The source emits `printk`/`pr_*` diagnostics, so boot logs can confirm whether its setup path ran and whether controller state looked sane.
