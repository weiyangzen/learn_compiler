# Research: sources/linux/drivers/spi/spi-geni-qcom.c

## Purpose
Qualcomm GENI/QUP SPI controller driver for device-tree matched `qcom,geni-spi` controllers. It supports host mode and target mode, runtime/system PM, FIFO/SE-DMA transfers, and optional GPI DMA when the GENI FIFO interface is disabled.

## Important APIs/Data Structures
- `struct spi_geni_master` stores the GENI serial engine, FIFO geometry, current speed/word length, transfer byte counters, completions, IRQ, spinlock, DMA channels, and current transfer mode.
- SPI core hooks: `prepare_message`, `transfer_one`, `can_dma`, `handle_err`, and `target_abort`.
- GENI helpers from `linux/soc/qcom/geni-se.h` handle protocol loading, packing, mode selection, command setup/cancel/abort, ICC bandwidth votes, and SE resource power.
- DMA paths use standard DMA engine APIs plus Qualcomm GPI SPI peripheral configuration.

## Control Flow
- `spi_geni_probe()` allocates a host or target controller depending on `spi-slave`, maps registers, gets the `se` clock, configures OPP/ICC/runtime PM, initializes the GENI engine, requests IRQ, and registers the controller.
- `spi_geni_init()` validates or loads the GENI SPI protocol, reads FIFO geometry, chooses oversampling, selects GPI DMA or FIFO mode, initializes FIFO-mode registers, and disables automatic CS toggling in host mode.
- `spi_geni_prepare_message()` applies per-message FIFO-mode chip-select, CPOL/CPHA, loopback, CS polarity, and runtime clock setup.
- `spi_geni_transfer_one()` rejects transfers while abort is pending, ignores zero-length transfers, then dispatches to `setup_se_xfer()` for FIFO/SE-DMA or `setup_gsi_xfer()` for GPI DMA.
- FIFO transfers push/pull data in `geni_spi_handle_tx()` and `geni_spi_handle_rx()` from `geni_spi_isr()`. Completion is signaled with `spi_finalize_current_transfer()`.
- Error handling uses `handle_se_timeout()` or `handle_gpi_timeout()` to cancel/abort commands, reset DMA engines when needed, and clear current transfer state.

## Dependencies
- Requires platform IRQ, MMIO resource, `se` clock, parent QUP wrapper data, GENI SE support, interconnect support, runtime PM, and optional OPP table.
- DMA depends on DMA mapping, DMA engine, and `linux/dma/qcom-gpi-dma.h`; TX channel is required for GPI DMA transactions.
- Device-tree binding supplies `qcom,geni-spi` and may supply `spi-slave`.

## Integration Points
- Registers as a `platform_driver` named `geni_spi`.
- Exposes SPI controller capabilities: 4 chip selects, 4-32 bits per word, CPOL/CPHA/LOOP/CS_HIGH, GPIO descriptors, and automatic runtime PM.
- Uses SPI core DMA mapping through `dma_map_dev = dev->parent`, and reports DMA eligibility through `geni_can_dma()`.
- Target mode integrates through `devm_spi_alloc_target()` and `target_abort`.

## Risks
- Transfer completion is IRQ/DMA callback driven; stale `cur_xfer` state or missed abort completions can stall the SPI message.
- FIFO fallback from GPI DMA is attempted even when hardware reports FIFO disabled, which may hide integration mistakes but can fail later if FIFO is truly unusable.
- Non-byte-aligned and unusual `bits_per_word` paths depend on correct packing and word-count calculations.
- GPI DMA always prepares TX, even for RX-only operations; dummy TX mapping must be valid.
- Runtime PM resume restores only the current SE clock vote, so clock/OPP state bugs can surface after suspend.

## Test/Build Signals
- Build coverage requires kernel configs for SPI, Qualcomm GENI SE, PM runtime, DMA engine, and platform OF probing.
- Probe-time signals include firmware/protocol validation, OPP table acceptance, ICC bandwidth setup, IRQ request success, and DMA channel fallback messages.
- Runtime validation should exercise FIFO, SE-DMA, GPI DMA, host/target mode, CPOL/CPHA/CS_HIGH/LOOP, timeout recovery, runtime suspend/resume, and non-8-bit word lengths.
