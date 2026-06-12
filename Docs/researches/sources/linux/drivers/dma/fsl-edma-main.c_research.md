# Research: sources/linux/drivers/dma/fsl-edma-main.c

## Purpose
This file is the platform wrapper and SoC-variant dispatcher for the Freescale/NXP eDMA family. It handles probe/remove, DT translation, IRQ topology setup, PM-domain attachment, suspend/resume policy, and installation of the common DMAEngine operations defined in `fsl-edma-common.c`.

## Important APIs/Data Structures
- IRQ handlers: `fsl_edma_tx_handler()`, `fsl_edma_err_handler()`, `fsl_edma_irq_handler()`, `fsl_edma3_tx_handler()`, `fsl_edma3_err_handler_per_chan()`, `fsl_edma3_err_handler_shared()`, `fsl_edma3_or_err_handler()`, and their grouped variants.
- DT translation hooks: `fsl_edma_xlate()` for DMAMUX-based variants and `fsl_edma3_xlate()` for newer direct/chmux variants.
- IRQ setup callbacks: `fsl_edma_irq_init()`, `fsl_edma2_irq_init()`, `fsl_edma3_irq_init()`, `fsl_edma3_or_irq_init()`, and teardown `fsl_edma_irq_exit()`.
- Power-domain helpers: `fsl_edma3_attach_pd()`, `fsl_edma3_detach_pd()`, and the devm wrapper.
- SoC descriptor tables such as `vf610_data`, `imx8qm_data`, `imx95_data5`, and `s32g2_data` populate `struct fsl_edma_drvdata`.
- Lifecycle hooks: `fsl_edma_probe()`, `fsl_edma_remove()`, `fsl_edma_suspend_late()`, and `fsl_edma_resume_early()`.

## Control Flow
Probe is the dominant flow:
1. `device_get_match_data()` selects the SoC-specific `fsl_edma_drvdata`.
2. The driver reads `dma-channels` and optional `dma-channel-mask`, allocates one engine object sized for all channels, maps controller/MMIO resources, enables block clocks, and optionally attaches per-channel PM domains.
3. Each unmasked channel is initialized with names, MMIO TCD address, optional per-channel clock, virt-dma state, and initial mux/TCD reset.
4. The selected `setup_irq` callback configures the appropriate IRQ model for that SoC generation.
5. The DMAEngine capability and operation table is filled using the common functions.
6. The driver registers the DMAEngine device and then registers itself as an OF DMA controller, choosing either `fsl_edma_xlate()` or `fsl_edma3_xlate()`.

At runtime, IRQ handlers feed completion and error events into the common code, while suspend/resume marks all channels suspended/running and reprograms mux/TCD baseline state after resume.

## Dependencies
- DT bindings from `<dt-bindings/dma/fsl-edma.h>`.
- Platform, OF DMA, clock, PM runtime, PM-domain, and DMA mapping infrastructure.
- Shared eDMA definitions and common helpers from `fsl-edma-common.h`.

## Integration Points
- Integrates with many SoC-specific DT compatibles through `fsl_edma_dt_ids`.
- Bridges OF DMA request cells into per-channel state such as `srcid`, priority, RX/remote/multi-fifo flags, and optional mux selection.
- Installs the shared DMAEngine callbacks from `fsl-edma-common.c` into the registered `dma_device`.

## Risks
- Variant behavior is driven heavily by `drvdata->flags`. A wrong flag combination would produce subtle breakage in IRQ routing, register layout, muxing, or TCD width handling.
- `fsl_edma_srcid_in_use()` enforces exclusivity in software only; external mux changes would bypass that safety.
- Suspend forcibly disables active channels and warns instead of guaranteeing graceful quiesce, so client ordering during system suspend matters.
- Probe assumes DT resources are ordered consistently for controller, status, mux, and IRQ resources across many variants.

## Test/Build Signals
- Build signals include successful match-table resolution and compilation of all variant-specific flag/data initializers.
- Runtime signals are successful probe for supported compatibles, correct OF DMA translation, correct IRQ requests for each IRQ model, and suspend/resume without stuck channels.
- Error logs for invalid DTS interrupt counts, duplicate `srcid`, PM-domain attach failure, and DMAEngine registration failure are useful integration signals.
