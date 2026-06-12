# Research: sources/linux/drivers/spi/spi-offload-trigger-adi-util-sigma-delta.c

## Purpose

This file provides a small SPI offload trigger provider for Analog Devices util-sigma-delta SPI hardware. It registers a data-ready trigger source with the SPI offload core after ensuring the device clock is enabled.

## Important APIs/data structures

- `adi_util_sigma_delta_match()` accepts only `SPI_OFFLOAD_TRIGGER_DATA_READY` requests with zero trigger arguments.
- `adi_util_sigma_delta_ops` contains the trigger operation table and currently only supplies `.match`.
- `adi_util_sigma_delta_probe()` obtains an enabled clock and registers a `struct spi_offload_trigger_info` using the device firmware node.
- The trigger provider API is `devm_spi_offload_trigger_register()`.

## Control flow

On platform probe, the driver builds a trigger info object with `dev_fwnode(dev)` and the local ops table. It calls `devm_clk_get_enabled()` to turn on the hardware clock. If the clock is unavailable, probe fails through `dev_err_probe()`. If the clock is available, the driver registers the trigger provider with the SPI offload core and relies on devm cleanup for teardown.

When a consumer asks the offload core for a trigger referenced by firmware, the offload core will call this provider's `.match` callback. The callback succeeds only for data-ready trigger type and no cells/arguments.

## Dependencies

The driver depends on the SPI offload provider and type headers, platform-driver binding, firmware-node properties, module/OF device-table infrastructure, and Linux clock management. It does not directly perform SPI transfers or expose a SPI controller.

## Integration points

The OF compatible string is `"adi,util-sigma-delta-spi"`. The offload core integration is entirely through `devm_spi_offload_trigger_register()`, which places the trigger in the shared offload trigger registry. Consumers reference the provider through firmware `trigger-sources` relationships handled in `spi-offload.c`.

## Risks

Because the ops table has no validate/enable/disable/request/release callbacks, all behavior beyond matching is delegated to the provider hardware being ready once the clock is enabled. Consumers expecting additional runtime configuration receive unsupported behavior from the offload core where relevant. A missing or disabled clock prevents registration.

## Test/build signals

Build and bind signals include `module_platform_driver(adi_util_sigma_delta_driver)`, `MODULE_DEVICE_TABLE(of, adi_util_sigma_delta_of_match_table)`, module metadata, and the direct probe path. Runtime validation is minimal: clock acquisition is the primary probe-time signal, and trigger matching is constrained by type and argument count.
