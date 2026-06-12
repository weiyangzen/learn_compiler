# Research: sources/linux/include/linux/spi/offload/consumer.h

## Purpose
This header declares the consumer-side API for SPI offload instances, triggers, and stream DMA channels.

## Important APIs/data structures
The API includes `devm_spi_offload_get()`, `devm_spi_offload_trigger_get()`, `spi_offload_trigger_validate()`, `spi_offload_trigger_enable()`, `spi_offload_trigger_disable()`, `devm_spi_offload_tx_stream_request_dma_chan()`, and `devm_spi_offload_rx_stream_request_dma_chan()`. It imports the `SPI_OFFLOAD` module namespace and uses shared types from `offload/types.h`.

## Control flow
Consumer drivers request an offload for a specific SPI device and required capabilities, obtain a trigger of a selected type, validate trigger configuration, enable/disable it, and optionally request TX/RX stream DMA channels.

## Dependencies
It depends on module namespace support, shared SPI offload types, devices, SPI devices, DMA channel forward declarations through shared types, and devres-managed lifetime conventions.

## Integration points
It connects SPI peripheral drivers that can use hardware offload with provider drivers that implement triggers or streaming paths.

## Risks
Consumers must validate trigger configuration before enabling. Requested capabilities must match provider support. DMA channels returned for stream paths are specialized and may not behave like ordinary SPI buffer DMA.

## Test/build signals
Build signals include namespace import and consumer driver compilation. Runtime signals include successful offload matching, trigger enable/disable, and DMA channel allocation.
