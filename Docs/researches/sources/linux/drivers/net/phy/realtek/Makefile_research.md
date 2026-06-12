# Research: sources/linux/drivers/net/phy/realtek/Makefile

## Purpose
This Makefile builds the Realtek PHY driver as a composite object and conditionally includes hwmon support.

## Important APIs/Data Structures
- `realtek-y += realtek_main.o` always includes the main Realtek PHY implementation in the composite object.
- `realtek-$(CONFIG_REALTEK_PHY_HWMON) += realtek_hwmon.o` adds temperature-monitoring support when enabled.
- `obj-$(CONFIG_REALTEK_PHY) += realtek.o` builds the composite object as built-in or module depending on `REALTEK_PHY`.

## Control Flow
There is no runtime control flow. kbuild composes `realtek.o` from mandatory and optional objects based on configuration.

## Dependencies
- Depends on symbols from `sources/linux/drivers/net/phy/realtek/Kconfig`.
- Optional `realtek_hwmon.o` depends on HWMON availability enforced by Kconfig.

## Integration Points
- Links `realtek_hwmon.c` into the same module/object as `realtek_main.c`, allowing the main driver to call `rtl822x_hwmon_init()`.
- Exposes one build target, `realtek.o`, to the parent PHY driver build.

## Risks
- The prototype in `realtek.h` must remain available regardless of hwmon selection, while call sites must be compatible with optional linking.
- Adding more optional objects requires matching Kconfig constraints to avoid unresolved symbols.

## Test/Build Signals
- Build Realtek PHY with and without `CONFIG_REALTEK_PHY_HWMON`.
- Verify built-in and module builds produce the expected composite object contents.
