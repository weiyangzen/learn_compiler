# Research: sources/linux/drivers/dpll/zl3073x/Kconfig

## Purpose
This Kconfig file declares configuration switches for the Microchip ZL3073x DPLL/PTP/SyncE driver family and its I2C and SPI transport frontends.

## Important APIs/Data Structures
The key configuration symbols are `CONFIG_ZL3073X`, `CONFIG_ZL3073X_I2C`, and `CONFIG_ZL3073X_SPI`. The base driver selects `DPLL`, `NET_DEVLINK`, and `REGMAP`; the transport variants select `REGMAP_I2C` or `REGMAP_SPI` and depend on the matching bus subsystem.

## Control Flow
Kconfig evaluation decides whether the core object and bus wrappers are built into the kernel, built as modules, or omitted. The transport options both `select ZL3073X`, ensuring the core driver is pulled in when a bus-specific module is enabled.

## Dependencies
This file depends on the kernel Kconfig infrastructure and on symbols provided by networking, devlink, regmap, I2C, and SPI subsystems. It is paired with the local `Makefile`.

## Integration Points
The resulting symbols control the object lists in `zl3073x/Makefile` and therefore determine whether `core.c`, `dpll.c`, `devlink.c`, firmware flashing support, and transport probes are compiled.

## Risks
Incorrect dependencies or selects would either hide the driver from valid configurations or produce link/build failures due to missing subsystems. Because the driver exposes devlink and DPLL interfaces, dropping those selects would create incomplete builds.

## Test/Build Signals
Successful `menuconfig` exposure and kernel builds for `CONFIG_ZL3073X=m`, `CONFIG_ZL3073X_I2C=m`, and `CONFIG_ZL3073X_SPI=m` are the primary signals. COMPILE_TEST on the base symbol broadens compile coverage even on systems without matching hardware.
