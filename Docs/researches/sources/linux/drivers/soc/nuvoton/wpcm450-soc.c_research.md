# Research: sources/linux/drivers/soc/nuvoton/wpcm450-soc.c

## Purpose
This module identifies Nuvoton WPCM450 SoCs by reading the GCR product ID register and registering a Linux SoC bus device with family, SoC ID, and revision.

## Important APIs/Data Structures
`struct revision` maps numeric PDID revision bytes to names such as `Z1`, `Z2`, `Z21`, and `A1` through `A3`. `get_revision()` performs the lookup. Static globals `wpcm450_attr` and `wpcm450_soc` hold the registered `soc_device_attribute` and `soc_device`.

## Control Flow
`wpcm450_soc_init()` exits silently unless the machine is compatible with `nuvoton,wpcm450`. It looks up the `nuvoton,wpcm450-gcr` syscon regmap, reads `GCR_PDID`, validates the chip ID against `CHIP_WPCM450`, maps the revision, allocates attributes, and calls `soc_device_register()`. Module exit unregisters the SoC device and frees the attribute.

## Dependencies
The driver depends on OF machine compatibility, syscon regmap lookup, regmap reads, dynamic allocation, and the SoC bus. Kconfig selects `SOC_BUS`.

## Integration Points
The driver integrates with the global control register syscon and Linux SoC bus. User space can consume the registered family, SoC ID, and revision through standard SoC bus sysfs files.

## Risks
Unknown chip IDs or revisions cause `-ENODEV`, so new silicon revisions need table updates. The module assumes the GCR syscon is available early enough at module init time. Registration uses static globals, so the implementation supports one WPCM450 SoC instance.

## Test/Build Signals
Build with `CONFIG_WPCM450_SOC=y/m`. Runtime checks should verify GCR PDID reads, expected SoC bus attributes, graceful no-op behavior on non-WPCM450 machines, and warning logs for unknown chip or revision values.
