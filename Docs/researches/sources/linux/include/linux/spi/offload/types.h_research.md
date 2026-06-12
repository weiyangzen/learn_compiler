# Research: sources/linux/include/linux/spi/offload/types.h

## Purpose
This header defines common SPI offload flags, capability bits, trigger configuration types, offload object layout, and provider operation callbacks shared by consumers and providers.

## Important APIs/data structures
Transfer flags include `SPI_OFFLOAD_XFER_TX_STREAM` and `SPI_OFFLOAD_XFER_RX_STREAM`. Capability bits include trigger support, static TX data, TX stream DMA, and RX stream DMA. `struct spi_offload_config` requests capabilities. `struct spi_offload` carries provider device, private data, ops, and supported transfer flags. Trigger types include data-ready and periodic triggers, with `struct spi_offload_trigger_config` and `spi_offload_trigger_periodic`. `struct spi_offload_ops` contains trigger and DMA-channel callbacks.

## Control flow
Consumers request an offload with required capabilities. Providers return an offload object whose ops are used to enable triggers and optionally request stream DMA channels.

## Dependencies
It depends on bit macros, kernel integer types, and forward declarations for `struct device` and DMA channel types.

## Integration points
This is the shared contract between SPI offload consumers, trigger providers, controller providers, and DMA streaming integrations.

## Risks
Capability flags and transfer flags must be interpreted consistently by both sides. Periodic trigger `offset_ns` requires specialized synchronization hardware and should be zero when unsupported.

## Test/build signals
Build signals are shared inclusion by consumer and provider headers. Runtime signals include capability matching and correct trigger/DMA behavior for offloaded transfers.
