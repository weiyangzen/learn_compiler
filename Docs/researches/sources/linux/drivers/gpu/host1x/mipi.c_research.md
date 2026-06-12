# Research: sources/linux/drivers/gpu/host1x/mipi.c

## Purpose
Provides a small provider/request API for Tegra MIPI calibration devices used by CSI/DSI clients.

## Important APIs/data structures
`tegra_mipi_enable()`, `tegra_mipi_disable()`, `tegra_mipi_start_calibration()`, `tegra_mipi_finish_calibration()`, `tegra_mipi_request()`, `tegra_mipi_free()`, and `devm_tegra_mipi_add_provider()` export the calibration interface.

## Control flow
A single provider registers its device node and operation table. Clients parse `nvidia,mipi-calibrate`, verify the phandle matches the provider, allocate a handle, take a platform-device reference, store pad arguments, and call provider ops for enable/disable/calibration. Managed provider removal clears the global provider.

## Dependencies
Depends on OF phandle parsing, platform-device lookup/reference management, devm actions, and `linux/tegra-mipi-cal.h` operation definitions.

## Integration points
Registered alongside the host1x platform driver from `dev.c`, but serves display/camera MIPI calibration users through exported symbols.

## Risks
Only one provider is supported globally. Request failure paths must balance OF node and platform-device references; clients must call `tegra_mipi_free()`.

## Test/build signals
Runtime signals include successful phandle resolution, provider `-EBUSY` protection, and calibration ops returning provider-specific status.
