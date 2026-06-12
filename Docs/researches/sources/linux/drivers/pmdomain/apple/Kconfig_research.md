# Research: sources/linux/drivers/pmdomain/apple/Kconfig

## Purpose
This Kconfig file exposes Apple SoC PMGR power-state control support.

## Important APIs/Data Structures
It defines `APPLE_PMGR_PWRSTATE`, a bool option gated by `ARCH_APPLE || COMPILE_TEST`, depending on `PM` and selecting `REGMAP`, `MFD_SYSCON`, `PM_GENERIC_DOMAINS`, and `RESET_CONTROLLER`.

## Control Flow
When enabled, Kconfig ensures the PMGR driver has the generic PM-domain, syscon/regmap, and reset-controller infrastructure it needs.

## Dependencies
The option is intended for Apple SoCs or compile-test builds with PM support.

## Integration Points
The Apple PM-domain Makefile builds `pmgr-pwrstate.o` when this symbol is selected.

## Risks
As a bool, the driver is built-in rather than modular; changing that affects boot ordering and reset-provider availability. Missing selected dependencies would break the provider or reset controller.

## Test/Build Signals
Build Apple defconfigs and `COMPILE_TEST` configurations with PM enabled. Confirm the option is hidden when neither Apple architecture nor compile-test applies.
