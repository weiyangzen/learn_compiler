# Research: sources/linux/drivers/phy/apple/Kconfig

## Purpose
This Kconfig fragment defines the Apple Type-C PHY driver option. It makes `PHY_APPLE_ATC` selectable for Apple Silicon systems and compile-test builds.

## Important APIs/Data Structures
The sole symbol is `PHY_APPLE_ATC`, a tristate option named "Apple Type-C PHY". It selects `GENERIC_PHY` and `APPLE_TUNABLE`, and depends on `TYPEC` plus either Apple ARM64 architecture support or a restricted compile-test condition.

## Control Flow
Kconfig evaluation exposes the option when dependencies match. If enabled as built-in or module, the Makefile can build the Apple ATC PHY object. The help text documents supported protocols: USB2, USB3, USB4, Thunderbolt, and DisplayPort.

## Dependencies
Direct dependencies are `(ARM64 && ARCH_APPLE) || (COMPILE_TEST && !GENERIC_ATOMIC64)` and `TYPEC`. Selected dependencies are generic PHY support and Apple tunable parsing.

## Integration Points
The symbol is consumed by `drivers/phy/apple/Makefile`, where it builds `phy-apple-atc.o`. It also links the driver to Type-C switch/mux and firmware tunable infrastructure expected by `atc.c`.

## Risks
The compile-test condition excludes `GENERIC_ATOMIC64`; changes to architecture constraints can silently narrow build coverage. Because `APPLE_TUNABLE` is selected, missing tunable support would affect the driver even if generic PHY dependencies are met.

## Test/Build Signals
Build signals are visibility of `CONFIG_PHY_APPLE_ATC`, successful module or built-in compilation, and the module name `phy-apple-atc` when selected as `m`.
