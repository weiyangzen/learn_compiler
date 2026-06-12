# Research: sources/linux/arch/sh/drivers/dma/dma-sh.c

## Purpose
DMA-engine implementation file at `sources/linux/arch/sh/drivers/dma/dma-sh.c`. It binds specific SH DMA hardware or bridge logic to the common DMA API.

## Important APIs/Data Structures
- Functions or entry points: `dma_find_base`, `dma_base_addr`, `get_dmte_irq`, `calc_xmit_shift`, `dma_tei`, `sh_dmac_request_dma`, `sh_dmac_free_dma`, `sh_dmac_configure_channel`, ....
- Data structures: `dma_ops`, `dma_info`.
- Key macros or constants: `RS_DUAL`, `NR_DMAOR`, `dmaor_read_reg(n)`, `dmaor_write_reg(n, data)`, `NR_DMAE`.

## Control Flow
Initialization is anchored by initcall hooks such as `sh_dmac_init`. Within the file, the main callable steps revolve around `dma_find_base`, `dma_base_addr`, `get_dmte_irq`, `calc_xmit_shift`, `dma_tei`, `sh_dmac_request_dma`, ..., with early setup registering devices, IRQ paths, or helper tables before generic subsystems probe.

## Dependencies
- Included headers: `<linux/init.h>`, `<linux/interrupt.h>`, `<linux/module.h>`, `<linux/io.h>`, `<mach-dreamcast/mach/dma.h>`, `<asm/dma.h>`, `<asm/dma-register.h>`, `<cpu/dma-register.h>`, ....
- Observed subsystem dependencies: `MMIO register access`, `IRQ core APIs`, `DMA subsystem types`.

## Integration Points
- Sits between SH board code or platform setup and the DMA clients that request channels through the architecture DMA API.
- Call-level integration is visible through symbols such as `dma_find_base`, `dma_base_addr`, `get_dmte_irq`, `calc_xmit_shift`, `dma_tei`, ....

## Risks
- Direct register programming makes ordering, address constants, and bit definitions critical; a single wrong value can break board bring-up or hang the bus.
- IRQ setup bugs tend to manifest as lost interrupts, interrupt storms, or wakeup failures, and they are hard to isolate once the wrong mapping is installed.
- DMA paths are concurrency-sensitive: stale residue tracking, ownership bugs, or bad address programming can corrupt memory outside the requesting device.

## Test/Build Signals
- Initcall presence (`sh_dmac_init`) means boot logs and successful subsystem registration are the first runtime checks.
- The source emits `printk`/`pr_*` diagnostics, so boot logs can confirm whether its setup path ran and whether controller state looked sane.
