# Research: sources/linux/arch/sh/drivers/dma/dmabrg.c

## Purpose
DMA-engine implementation file at `sources/linux/arch/sh/drivers/dma/dmabrg.c`. It binds specific SH DMA hardware or bridge logic to the common DMA API.

## Important APIs/Data Structures
- Functions or entry points: `dmabrg_call_handler`, `dmabrg_irq`, `dmabrg_disable_irq`, `dmabrg_enable_irq`, `dmabrg_request_irq`, `dmabrg_free_irq`, `dmabrg_init`.
- Exported symbols: `dmabrg_request_irq`, `dmabrg_free_irq`.
- Data structures: `dmabrg_handler`.
- Key macros or constants: `DMARSRA`, `DMAOR`, `DMACHCR0`, `DMABRGCR`, `DMAOR_BRG`, `DMAOR_DMEN`, `DMABRGI0`, `DMABRGI1`, ....

## Control Flow
Initialization is anchored by initcall hooks such as `dmabrg_init`. Within the file, the main callable steps revolve around `dmabrg_call_handler`, `dmabrg_irq`, `dmabrg_disable_irq`, `dmabrg_enable_irq`, `dmabrg_request_irq`, `dmabrg_free_irq`, ..., with early setup registering devices, IRQ paths, or helper tables before generic subsystems probe.

## Dependencies
- Included headers: `<linux/interrupt.h>`, `<linux/kernel.h>`, `<linux/slab.h>`, `<asm/dma.h>`, `<asm/dmabrg.h>`, `<asm/io.h>`.
- Observed subsystem dependencies: `MMIO register access`, `IRQ core APIs`, `DMA subsystem types`.

## Integration Points
- Sits between SH board code or platform setup and the DMA clients that request channels through the architecture DMA API.
- Call-level integration is visible through symbols such as `dmabrg_request_irq`, `dmabrg_free_irq`.

## Risks
- Direct register programming makes ordering, address constants, and bit definitions critical; a single wrong value can break board bring-up or hang the bus.
- IRQ setup bugs tend to manifest as lost interrupts, interrupt storms, or wakeup failures, and they are hard to isolate once the wrong mapping is installed.
- DMA paths are concurrency-sensitive: stale residue tracking, ownership bugs, or bad address programming can corrupt memory outside the requesting device.

## Test/Build Signals
- Initcall presence (`dmabrg_init`) means boot logs and successful subsystem registration are the first runtime checks.
- The source emits `printk`/`pr_*` diagnostics, so boot logs can confirm whether its setup path ran and whether controller state looked sane.
- Exported symbols imply link-time consumers across the architecture; unresolved-symbol or modpost failures are immediate integration signals.
