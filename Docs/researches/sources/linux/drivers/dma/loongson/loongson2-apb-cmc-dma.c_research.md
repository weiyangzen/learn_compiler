# Research: sources/linux/drivers/dma/loongson/loongson2-apb-cmc-dma.c

## Purpose
`loongson2-apb-cmc-dma.c` implements the Loongson-2 chain multi-channel DMA controller. It supports multiple independent channels, scatter-gather and cyclic slave transfers, residue reporting, and both OF and ACPI DMA-controller registration paths.

## Important APIs/Data Structures
- Core objects: `struct loongson2_cmc_dma_dev`, `struct loongson2_cmc_dma_chan`, `struct loongson2_cmc_dma_desc`, `struct loongson2_cmc_dma_sg_req`, and `struct loongson2_cmc_dma_chan_reg`.
- Transfer programming helpers: `loongson2_cmc_dma_set_xfer_param()`, `loongson2_cmc_dma_start_transfer()`, `loongson2_cmc_dma_configure_next_sg()`, and `loongson2_cmc_dma_handle_chan_done()`.
- DMAengine hooks: `loongson2_cmc_dma_prep_slave_sg()`, `loongson2_cmc_dma_prep_dma_cyclic()`, `loongson2_cmc_dma_issue_pending()`, `loongson2_cmc_dma_tx_status()`, `loongson2_cmc_dma_terminate_all()`, and `loongson2_cmc_dma_synchronize()`.
- Registration helpers: `loongson2_cmc_dma_acpi_controller_register()`, `loongson2_cmc_dma_of_controller_register()`, and the OF/ACPI translation/filter callbacks.

## Control Flow
- Probe obtains controller-specific config from match data, reads the channel count property, maps registers, enables an optional clock, initializes each `virt-dma` channel, registers the DMAengine device, requests one IRQ per hardware channel, and then registers DMA-controller frontends for ACPI and/or OF.
- `device_config` stores a `dma_slave_config`; later prep functions derive CCR, peripheral address, width, and item count from that state.
- SG prep materializes one register image per SG element; cyclic prep materializes one per period and optionally enables hardware circular mode when the buffer is a single period.
- `issue_pending()` starts hardware only when a channel has queued work and no active descriptor.
- On transfer-complete IRQ, the handler clears per-channel flags, advances cyclic work with callbacks and SG reprogramming, or completes one-shot descriptors and starts the next queued request.
- Residue reporting reads current hardware counters and adds remaining SG lengths from the software descriptor model.

## Dependencies
- Uses DMAengine, `virt-dma`, OF DMA, ACPI DMA translation/filter infrastructure, platform IRQs, optional clocks, and local MMIO helpers.
- Match data provides hardware-specific limits such as maximum channels and register stride.

## Integration Points
- Advertises `DMA_SLAVE`, `DMA_PRIVATE`, and `DMA_CYCLIC`.
- Supports both firmware models: OF clients use a two-argument xlate path, while ACPI clients use `acpi_dma_simple_xlate` plus a filter that seeds the stream selection bits.
- Device tree and ACPI both treat the driver as the DMA-controller provider for downstream peripherals.

## Risks
- Channel state spans queued descriptors, `next_sg` tracking, and hardware circular mode; cyclic and non-cyclic flows have different reprogramming behavior and can drift if callbacks or IRQ handling change.
- Width and item-count calculations are strict; unsupported bus widths or oversize item counts fail prep.
- OF and ACPI registration paths configure per-channel stream bits differently, so firmware mismatches can produce valid channels with wrong routing.

## Test/Build Signals
- No self-tests exist; health is measured through successful registration, IRQ handling, and correct residue/callback behavior under SG and cyclic loads.
- Build coverage includes both OF and ACPI code paths.
- The file contains strong runtime diagnostics for transfer-error IRQs and invalid property/channel configurations.
