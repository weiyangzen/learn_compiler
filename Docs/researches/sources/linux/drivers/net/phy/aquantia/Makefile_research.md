# Research: sources/linux/drivers/net/phy/aquantia/Makefile

## Purpose

This Makefile builds the Aquantia driver as a composite object from the main driver and optional support modules. It keeps firmware, LED, and hwmon implementation files under the Aquantia subdirectory.

## Important APIs/Data Structures

- `aquantia-objs` always includes `aquantia_main.o`, `aquantia_firmware.o`, and `aquantia_leds.o`.
- `aquantia-objs` conditionally includes `aquantia_hwmon.o` when `CONFIG_HWMON` is enabled.
- `obj-$(CONFIG_AQUANTIA_PHY) += aquantia.o` creates the final module or built-in object.

## Control Flow

Kbuild enters this directory when the parent Makefile selects `aquantia/`. It then links the listed objects into `aquantia.o`; `aquantia_hwmon.o` is added only for hwmon-enabled builds.

## Dependencies

This file depends on `CONFIG_AQUANTIA_PHY` from the local Kconfig and `CONFIG_HWMON` from the hwmon subsystem. The source files share declarations through `aquantia.h`.

## Integration Points

The object list aligns with function references in `aquantia_main.c`: probe always calls `aqr_firmware_load()` and LED callbacks are always present, while `aqr_hwmon_probe()` is compiled as a real function or an inline stub depending on hwmon reachability.

## Risks

If a function declaration in `aquantia.h` is moved behind a different config guard without matching this Makefile, `aquantia.o` can fail to link. The unconditional LED and firmware objects mean their dependencies must be selected or generally available whenever `AQUANTIA_PHY` is enabled.

## Test/Build Signals

Build signals are successful `CONFIG_AQUANTIA_PHY=m` with both `CONFIG_HWMON=y/m` and `CONFIG_HWMON=n`. The produced object should contain firmware and LED symbols in all builds and hwmon symbols only when configured.
