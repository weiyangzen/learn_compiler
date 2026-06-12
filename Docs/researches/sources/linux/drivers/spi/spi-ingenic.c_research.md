# Research: sources/linux/drivers/spi/spi-ingenic.c

## Purpose
SPI bus driver for Ingenic SoCs. It uses regmap over MMIO, supports several JZ/X SoC variants, PIO and DMA transfers, controller-managed chip select, and SPI core hardware prepare/unprepare hooks.

## Important APIs/Data Structures
- `struct jz_soc_info` describes bits-per-word mask, frame-length register field, endian control style, max speed, and native CS count.
- `struct ingenic_spi` stores SoC info, clock, memory resource, regmap, and frame-length regmap field.
- SPI hooks include `prepare_transfer_hardware`, `unprepare_transfer_hardware`, `prepare_message`, `set_cs`, `transfer_one`, and `can_dma`.
- Macro-generated `spi_ingenic_tx8/16/32()` implement PIO full-duplex FIFO service.

## Control Flow
- `spi_ingenic_probe()` obtains match data, allocates a host, gets clock and MMIO, initializes regmap/regmap-field, reads optional `num-cs`, sets controller hooks and capabilities, requests DMA if available, registers devm cleanup, and registers the controller.
- `spi_ingenic_prepare_hardware()` enables the clock, clears/initializes control and status registers, and enables the SSI engine.
- `spi_ingenic_prepare_message()` programs LSB/endian, loopback, CS selection, CPOL, CPHA, and CS polarity.
- `spi_ingenic_set_cs()` controls unfinished frame state, clears underrun/overrun status, waits for END on deassert, and flushes FIFOs.
- `spi_ingenic_transfer_one()` programs speed/frame length, then chooses DMA when the SPI core has mapped the transfer, otherwise PIO according to word width.
- DMA prepares RX and TX descriptors, finalizes the SPI transfer from the RX callback, and issues both channels.

## Dependencies
- Depends on OF match data, regmap, clock framework, DMA engine, DMA mapping, SPI internals, and platform MMIO.
- Supports compatible strings for `ingenic,jz4750-spi`, `jz4775`, `jz4780`, `x1000`, and `x2000`.

## Integration Points
- Registers platform driver `spi-ingenic`.
- Exposes `SPI_CONTROLLER_MUST_RX | SPI_CONTROLLER_MUST_TX`, so dummy buffers are expected for one-direction transfers.
- Uses SPI core DMA channels `ctlr->dma_tx` and `ctlr->dma_rx` if both can be requested.
- Uses GPIO descriptor support while also advertising native CS limits from SoC data.

## Risks
- `spi_ingenic_request_dma()` does not release TX if RX request fails until devm cleanup runs after partial setup; probe continues only through warning path if request function returns nonzero.
- DMA finalization is tied to RX completion; TX-only semantics rely on MUST_RX dummy receive.
- PIO transfer length is divided by bytes-per-word without explicit remainder checks.
- `spi_ingenic_can_dma()` depends on slave caps and FIFO size; overlarge SG bursts fall back to PIO.

## Test/Build Signals
- Build requires SPI, OF, regmap MMIO, clock, and optional DMA.
- Probe tests should cover all compatible SoC data, missing match data, DMA present/absent, and `num-cs` override.
- Runtime tests should cover 8/16/32-bit PIO, DMA full-duplex/dummy buffers, CS_HIGH, LOOP, LSB_FIRST on both endian register styles, clock divider limits, and FIFO/status timeout paths.
