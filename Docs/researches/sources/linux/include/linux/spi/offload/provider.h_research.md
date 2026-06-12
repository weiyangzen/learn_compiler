# Research: sources/linux/include/linux/spi/offload/provider.h

## Purpose
This header declares the provider-side API for allocating SPI offload instances and registering trigger providers.

## Important APIs/data structures
`devm_spi_offload_alloc()` allocates an offload with provider private storage. `struct spi_offload_trigger_ops` defines match, request, release, validate, enable, and disable callbacks. `struct spi_offload_trigger_info` binds a firmware node, ops, and provider private state. Public helpers include `devm_spi_offload_trigger_register()` and `spi_offload_trigger_get_priv()`.

## Control flow
Provider drivers allocate offload objects, fill operations/capabilities in shared `spi_offload` state, register trigger information, and service consumer requests through the trigger ops lifecycle.

## Dependencies
It depends on module namespace support, shared offload types, firmware-node handles, devices, and devres-managed lifetime.

## Integration points
It connects SPI controller/offload hardware providers to consumer drivers through firmware-node matching and trigger operation callbacks.

## Risks
Trigger matching must be precise enough to avoid binding the wrong provider. Request/release and enable/disable callbacks must be balanced. Provider private data lifetime must outlive trigger callbacks.

## Test/build signals
Build signals include provider driver compilation with the `SPI_OFFLOAD` namespace. Runtime signals include successful trigger registration, consumer matching, validation, and clean release.
