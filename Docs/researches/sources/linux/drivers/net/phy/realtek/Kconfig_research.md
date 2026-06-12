# Research: sources/linux/drivers/net/phy/realtek/Kconfig

## Purpose
This Kconfig fragment defines Realtek PHY driver support and its optional hardware-monitoring feature.

## Important APIs/Data Structures
- `REALTEK_PHY` is a tristate option for RTL821x/RTL822x and fast Ethernet PHYs, and selects `PHY_PACKAGE`.
- `REALTEK_PHY_HWMON` is a bool nested under `REALTEK_PHY` that enables optional temperature sensor support.
- `REALTEK_PHY_HWMON` depends on `HWMON` and excludes the invalid built-in driver plus modular hwmon combination with `!(REALTEK_PHY=y && HWMON=m)`.

## Control Flow
There is no runtime control flow. The symbols drive whether `realtek.o` is built and whether `realtek_hwmon.o` is linked into it.

## Dependencies
- Depends on the generic `PHY_PACKAGE` selection for the Realtek driver.
- Optional hwmon support depends on the kernel HWMON subsystem and compatible built-in/module linkage.

## Integration Points
- Coordinates with `sources/linux/drivers/net/phy/realtek/Makefile`, where `REALTEK_PHY_HWMON` adds `realtek_hwmon.o` to the composite Realtek object.
- Controls whether the Realtek driver can expose PHY temperature readings through hwmon.

## Risks
- The module-linkage dependency prevents a built-in Realtek driver from calling a modular hwmon implementation; relaxing it can create unresolved symbols.
- Optional hwmon code must remain guarded so Realtek PHY builds still work without HWMON.

## Test/Build Signals
- Build combinations should include `REALTEK_PHY=m/y`, `REALTEK_PHY_HWMON=n/y`, and valid HWMON built-in/module combinations.
- Config checks should verify `REALTEK_PHY_HWMON` is unavailable for invalid built-in Realtek plus modular HWMON cases.
