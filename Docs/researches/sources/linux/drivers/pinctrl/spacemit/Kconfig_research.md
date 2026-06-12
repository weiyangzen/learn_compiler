# Research: sources/linux/drivers/pinctrl/spacemit/Kconfig

## Purpose

This Kconfig file exposes the SpacemiT K1/K3 pinctrl driver to kernel configuration. It defines the symbol that controls whether `pinctrl-k1.o` is built.

## Important APIs/Data Structures

The only config symbol is `PINCTRL_SPACEMIT_K1`, a boolean option named "SpacemiT K1/K3 SoC Pinctrl driver". It depends on `ARCH_SPACEMIT || COMPILE_TEST` and `OF`, defaults to `ARCH_SPACEMIT`, and selects `GENERIC_PINCTRL_GROUPS`, `GENERIC_PINMUX_FUNCTIONS`, and `GENERIC_PINCONF`.

## Control Flow

Kconfig has no runtime flow. During configuration, enabling this symbol causes the Makefile in the same directory to include `pinctrl-k1.o`. The selected generic pinctrl infrastructure enables the APIs used by `pinctrl-k1.c`.

## Dependencies

The symbol depends on device tree support and either a SpacemiT architecture build or compile-test coverage. It indirectly depends on the generic pinctrl, pinmux, and pinconf subsystems through selected symbols.

## Integration Points

This file integrates with `sources/linux/drivers/pinctrl/spacemit/Makefile`, which builds the driver when `CONFIG_PINCTRL_SPACEMIT_K1=y`. It also integrates with architecture configuration through `ARCH_SPACEMIT`.

## Risks

The help text says the driver can be built as a module named `pinctrl-k1`, but the symbol is `bool`, and `pinctrl-k1.c` uses `builtin_platform_driver`, so modular build behavior is not available from this Kconfig entry. Any expectation of `m` support would be misleading.

## Test/Build Signals

Build signals are `CONFIG_PINCTRL_SPACEMIT_K1=y` causing `pinctrl-k1.o` to compile and the selected generic pinctrl symbols being available. Compile-test builds should catch missing dependencies outside `ARCH_SPACEMIT`.
