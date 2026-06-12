# Research: sources/linux/drivers/spi/spi-offload.c

## Purpose

This file implements common SPI offload support for providers, consumers, trigger providers, and DMA stream helpers. It lets SPI controllers expose offload instances, lets peripheral drivers acquire them, maintains a global registry of firmware-node-addressed trigger providers, and coordinates trigger enable/disable with offload provider callbacks.

## Important APIs/data structures

- `struct spi_controller_and_offload` ties a consumer devm action to a controller and offload instance so `put_offload()` is balanced.
- `struct spi_offload_trigger` is the internal trigger object with list membership, kref, firmware node, mutex, ops table, and private provider data.
- `devm_spi_offload_alloc()` allocates provider-owned `struct spi_offload` plus private data.
- `devm_spi_offload_get()` calls a SPI controller's `get_offload()` callback and registers managed release.
- `devm_spi_offload_trigger_get()` resolves a provider's `trigger-sources` firmware reference and acquires a matching trigger.
- `spi_offload_trigger_validate()`, `spi_offload_trigger_enable()`, and `spi_offload_trigger_disable()` dispatch to trigger and offload ops.
- `devm_spi_offload_tx_stream_request_dma_chan()` and `devm_spi_offload_rx_stream_request_dma_chan()` request provider-exposed DMA channels.
- `devm_spi_offload_trigger_register()` registers trigger providers.

## Control flow

Offload providers allocate offload instances with `devm_spi_offload_alloc()` and implement controller/provider operations elsewhere. Consumers call `devm_spi_offload_get()`, which validates inputs, checks for a controller `get_offload()` callback, obtains an offload, and adds a devm action that later calls `put_offload()`.

Trigger providers call `devm_spi_offload_trigger_register()`, which validates the firmware node and match op, allocates an internal trigger, initializes locking and kref state, stores ops/private data, adds it to the global trigger list under `spi_offload_triggers_lock`, and registers a devm unregister action. Unregister removes it from the list, clears ops/private data under the trigger lock, and drops the provider reference.

Consumers call `devm_spi_offload_trigger_get()`, which reads the offload provider device's `trigger-sources` firmware reference, searches the global trigger list by fwnode and provider `.match`, optionally calls provider `.request`, increments the trigger kref, and registers a devm release action. Enable first calls the offload provider's `trigger_enable()` if present, then the trigger provider's `enable()` if present; trigger enable failure unwinds the offload enable. Disable calls offload `trigger_disable()` and then trigger `disable()` if the trigger provider is still present.

## Dependencies

The implementation depends on firmware-node property references, Linux list/mutex/kref primitives, managed device actions, DMA engine channels, SPI controller callbacks, and the offload consumer/provider/type public headers. All exported symbols use the `SPI_OFFLOAD` default namespace.

## Integration points

The file exports the public offload API used by SPI controller drivers, peripheral consumers, and trigger-provider platform drivers. Trigger lookup is firmware-node based and expects a `trigger-sources` reference plus `#trigger-source-cells`. DMA helpers integrate provider-specific offload stream channels with the DMA engine and devm release.

## Risks

The global trigger registry depends on correct provider lifetime and fwnode matching. If a provider unregisters while a consumer still holds a trigger, ops/private data are nulled and later calls fail with `-ENODEV`, so consumers must handle disappearing providers. `spi_offload_trigger_disable()` calls the offload provider's disable before taking the trigger lock, while enable takes the trigger lock before calling offload enable; that asymmetry is intentional in this code but worth reviewing when adding providers with complex locking. Missing optional ops produce `-EOPNOTSUPP` or no-op behavior depending on API.

## Test/build signals

Build signals are the `EXPORT_SYMBOL_GPL()` exports under the `SPI_OFFLOAD` namespace. Runtime signals include input validation returning `-EINVAL`, no-provider paths returning `-ENODEV`/`-EPROBE_DEFER`, managed action unwinding via `devm_add_action_or_reset()`, kref cleanup, and provider operation return codes.
