# Research: sources/linux/drivers/soc/nuvoton/Kconfig

## Purpose
This Kconfig file declares the Nuvoton WPCM450 SoC identification driver option.

## Important APIs/Data Structures
The single symbol is `WPCM450_SOC`, a tristate menuconfig defaulting to `y` when `ARCH_WPCM450` is enabled. It selects `SOC_BUS` so the driver can register a `soc_device`.

## Control Flow
During configuration, enabling `WPCM450_SOC` causes the sibling Makefile to build `wpcm450-soc.o`. The help text describes that the driver reports SoC model and revision.

## Dependencies
There is no explicit `depends on`, but the default is architecture-sensitive and `SOC_BUS` is selected. Runtime behavior depends on OF-compatible WPCM450 machines and a GCR syscon node.

## Integration Points
The config symbol gates the SoC information path implemented in `wpcm450-soc.c`. User space sees the result through the Linux SoC bus once the module registers the device.

## Risks
Because no architecture dependency blocks manual selection, compile-test style builds can enable it beyond WPCM450 as long as required infrastructure is present. If `SOC_BUS` semantics change, this symbol is the place that ensures the dependency.

## Test/Build Signals
Config tests should confirm `ARCH_WPCM450` defaults it on and that `CONFIG_WPCM450_SOC=m` or `y` builds `wpcm450-soc.o` with `SOC_BUS` selected.
