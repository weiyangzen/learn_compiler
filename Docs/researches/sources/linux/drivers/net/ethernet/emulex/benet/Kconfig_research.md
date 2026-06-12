# Research: sources/linux/drivers/net/ethernet/emulex/benet/Kconfig

## Purpose

This Kconfig file defines configuration symbols for the Emulex/ServerEngines be2net 10Gbps NIC driver and its optional feature/chipset support. It controls whether the driver is built and which chip families and hardware monitoring features are compiled in.

## Important APIs/data structures

- `config BE2NET` is a tristate driver option for the BladeEngine/OneConnect NIC driver and depends on `PCI`.
- `config BE2NET_HWMON` enables thermal sensor exposure when both `BE2NET` and `HWMON` are available; it prevents an invalid built-in driver depending on modular HWMON.
- `config BE2NET_BE2`, `BE2NET_BE3`, `BE2NET_LANCER`, and `BE2NET_SKYHAWK` are boolean chipset-family selectors, each depending on `BE2NET` and defaulting to `y`.
- A warning comment appears when `BE2NET` is enabled but all chipset selectors are disabled.

## Control flow

When users enable `BE2NET`, the configuration menu offers optional HWMON support and four chip-family gates. Those booleans influence conditional compilation in files such as `be.h`, where chip-detection macros collapse to either PCI device checks or constant false expressions depending on the selected chipset support.

## Dependencies

`BE2NET` depends on `PCI`. `BE2NET_HWMON` depends on `BE2NET`, `HWMON`, and not the invalid `BE2NET=y && HWMON=m` combination. The chipset booleans depend only on `BE2NET`. The file is reached from the parent Emulex Kconfig when `NET_VENDOR_EMULEX` is enabled.

## Integration points

This file integrates with kbuild through `CONFIG_BE2NET`, which controls the parent and local Makefile rules. It integrates with C code through `CONFIG_BE2NET_*` feature macros, especially the chip-family predicates in `be.h`, and through `CONFIG_BE2NET_HWMON` for temperature sensor support in implementation files.

## Risks

The driver can be configured with all chip-family booleans disabled; Kconfig emits only a warning comment, so the resulting driver may compile but be practically useless. The HWMON dependency must preserve built-in/module consistency. Defaults of `y` maximize hardware support but also compile more conditional paths, so code changes under any chip gate need build coverage.

## Test/build signals

Configuration tests should cover `BE2NET=y`, `BE2NET=m`, and unset, plus HWMON built-in/module combinations. Build matrix signals include compiling with each chip-family selector individually disabled and all enabled, verifying that chip predicate macros in `be.h` compile and that `be2net.o` is emitted when `CONFIG_BE2NET` is set.
