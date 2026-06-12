# Research: sources/linux/drivers/video/fbdev/omap/sossi.c

## Purpose
This file implements the OMAP1 Special OptimiSed Screen Interface as a legacy `lcd_ctrl_extif`. It provides the external bus operations needed by an external LCD controller such as HWA742: command/data writes, reads, area transfer via LCD DMA, timing conversion, bus-width selection, and tear-sync support.

## Important APIs/Data Structures
The exported object is `struct lcd_ctrl_extif omap1_ext_if`. Global `sossi` state stores MMIO base, functional clock, parent clock rate, lock, bus-pick settings, tear-sync state, LCDC callback, pending VSYNC DMA counter, read/write timing values, last access type, and `fbdev`. Register helpers wrap `readl/readw/readb` and writes to the SoSSI MMIO block.

## Control Flow
`sossi_init()` maps registers, gets clocks, resets and enables the SoSSI block, validates the ID sync pattern, registers a LCDC DMA completion callback, configures DMA mode, requests the external match IRQ, and leaves the clock disabled. Timing conversion maps `extif_timings` picosecond values to SoSSI tick fields. Command/data writes enable the clock, set write timing and bus width, set CMD/DATA state, program transfer cycles, push FIFO data, wait for completion, and disable the clock. `sossi_transfer_area()` prepares a DMA-mode data transfer and either starts LCD DMA immediately or defers it until the tear-sync IRQ.

## Dependencies
The file depends on OMAP1 IO, OMAP DMA, clocks, IRQs, `omapfb.h`, `lcd_dma.h`, and `lcdc.h`. It assumes OMAP SoSSI registers at `0xfffbac00` and OMAP1 module-control registers.

## Integration Points
`hwa742.c` calls this through `lcd_ctrl_extif`. `lcdc.c` notifies SoSSI when LCD DMA completes through `omap_lcdc_set_dma_callback()`. `lcd_dma.c` is used to start/stop DMA for external transfers.

## Risks
Clock enable/disable sequencing is manual and must surround register/FIFO access. `sossi_cleanup()` does not free the match IRQ in the visible code, so teardown symmetry is a risk. Tear-sync pending state is protected by a spinlock, but transfer state itself is global and single-client. Timing conversion returns errors when requested values cannot fit hardware fields.

## Test/Build Signals
Build requires `CONFIG_FB_OMAP_LCDC_EXTERNAL` style integration and OMAP1 SoSSI symbols. Runtime signals include successful sync-pattern validation, `SoSSI version ... initialized`, no timing conversion failures, match IRQ delivery, and LCD DMA callback completion after external window updates.
