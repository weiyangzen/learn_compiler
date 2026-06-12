# Research: sources/linux/drivers/spi/spi-intel-platform.c

## Purpose
Platform-device frontend for the Intel PCH/PCU SPI flash controller core. It is a thin adapter for non-PCI enumeration that supplies platform data and an MMIO resource to `intel_spi_probe()`.

## Important APIs/Data Structures
- Uses `struct intel_spi_boardinfo` from platform data to select controller type and optional writeable callback.
- Calls `devm_platform_ioremap_resource()` for MMIO resource 0.
- Reuses shared `intel_spi_groups` sysfs attributes and `intel_spi_probe()`.

## Control Flow
- `intel_spi_platform_probe()` reads platform data from `dev_get_platdata()`, rejects missing boardinfo, maps the first MMIO resource, and delegates to the shared Intel SPI core.
- `module_platform_driver()` registers the driver with name `intel-spi`.

## Dependencies
- Depends on platform device support, module support, shared Intel SPI core, and boardinfo supplied by the platform creator.
- Does not provide its own device-id table; binding is by platform driver name/alias.

## Integration Points
- Exposes the same core sysfs attribute group as the PCI frontend.
- Uses `MODULE_ALIAS("platform:intel-spi")` for module autoload in platform setups.
- All SPI-mem, MTD, and flash partition integration happens in `spi-intel.c`.

## Risks
- Missing or incorrect platform data causes immediate `-EINVAL` or wrong core register layout.
- No frontend-specific write-protect callback is provided; writeability depends entirely on supplied boardinfo.
- Resource 0 must be the core SPI MMIO block.

## Test/Build Signals
- Build requires platform bus support and the Intel SPI core.
- Probe validation should include missing platform data, bad MMIO resource, and successful handoff to `intel_spi_probe()`.
- Runtime behavior should match the core driver for the selected boardinfo type.
