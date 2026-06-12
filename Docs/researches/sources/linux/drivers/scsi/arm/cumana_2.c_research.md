# Research: sources/linux/drivers/scsi/arm/cumana_2.c

## Purpose
Implements the Cumana SCSI II expansion-card driver as a FAS216 client with optional real DMA, PIO fallback, pseudo-DMA reads, interrupt gating, and software-controllable bus termination.

## Important APIs/Data Structures
`struct cumanascsi2_info` embeds `FAS216_Info`, the expansion-card pointer, mapped base, terminator state, and a local `sg[256]` array for DMA. Board callbacks include `cumanascsi_2_dma_setup()`, `cumanascsi_2_dma_pseudo()`, and `cumanascsi_2_dma_stop()`. Expansion-card IRQ callbacks `cumanascsi_2_irqenable()`/`irqdisable()` toggle latch bits. `term[MAX_ECARDS]` is a module parameter for per-slot termination defaults.

## Control Flow
Probe requests resources, maps the MEMC aperture, allocates the host, records driver data, sets terminators, configures FAS216 register location/shift/clock/sync/disconnect capabilities, installs DMA callbacks, configures expansion-card IRQ status/mask, initializes FAS216, requests the IRQ, optionally requests and configures an IOMD DMA channel, then calls `fas216_add()`. `cumanascsi_2_intr()` delegates to `fas216_intr()`. DMA setup disables board DMA, then if a DMA channel is available and the transfer is large or required as real DMA, copies the current SCSI cursor to the local SG array, maps it, programs the DMA controller, sets latch direction/enables DMA, and returns `fasdma_real_all`; otherwise it returns `fasdma_pio`. Pseudo-DMA handles mostly inbound transfers through status/DRQ polling.

## Dependencies
Depends on Acorn expansion-card APIs, ARM DMA APIs, DMA mapping, SCSI host/EH APIs, `scsicam`, local `fas216.h`, and `arm_scsi.h` for `copy_SCp_to_sg()`.

## Integration Points
Registers an `ecard_driver` for `MANU_CUMANA/PROD_CUMANA_SCSI_2`. It uses the generic FAS216 queueing and EH implementation through `cumanascsi2_template`. Proc write handling accepts `CUMANASCSI2term=0/1` style commands, and `.show_info` merges board termination state with FAS216 host/stat/device reporting.

## Risks
The outbound pseudo-DMA path is disabled behind `#if 0` and currently prints `PSEUDO_OUT???`, so write fallback depends on real DMA or generic PIO behavior. `dma_map_sg()` return value is ignored. The local SG array has fixed capacity and relies on `copy_SCp_to_sg()` not exceeding `NR_SG`. Termination and interrupt control depend on correct latch bit programming. DMA is enabled only when the card's DMA channel is successfully requested.

## Test/Build Signals
Build requires FAS216, ARM DMA, DMA mapping, and expansion-card support. Runtime signals include terminator module-parameter behavior, IRQ handoff to FAS216, successful DMA-channel request and `FASCAP_DMA` enablement, large read/write transfers via real DMA, smaller PIO fallback, and proc show/write reporting.
