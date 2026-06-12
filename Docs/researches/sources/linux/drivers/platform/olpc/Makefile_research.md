# Research: sources/linux/drivers/platform/olpc/Makefile

## Purpose
This Makefile maps OLPC platform Kconfig symbols to the generic and XO-1.75-specific embedded-controller objects.

## Important APIs/Data Structures
- `obj-$(CONFIG_OLPC_EC) += olpc-ec.o` builds the generic EC command/regulator core.
- `obj-$(CONFIG_OLPC_XO175_EC) += olpc-xo175-ec.o` builds the XO-1.75 SPI EC transport.

## Control Flow
Kbuild evaluates the two `obj-*` assignments after Kconfig resolution. The generic core is included when `OLPC_EC` is selected, and the XO-1.75 transport is included when the leaf driver is enabled.

## Dependencies
The Makefile depends on the symbols defined in the adjacent Kconfig file and on the source files staying at the listed names.

## Integration Points
It connects Kconfig to the platform driver objects. The ordering allows the generic EC core and the SPI transport to be linked into the same built-in image or loaded as modules according to configuration.

## Risks
No composite object is defined, so each source must provide its own init and module metadata as appropriate. If Kconfig selection is changed, the generic core may be omitted while transport code expects `olpc_ec_driver_register()` and related APIs.

## Test/Build Signals
Expected build signals are `olpc-ec.o` present for `CONFIG_OLPC_EC` and `olpc-xo175-ec.o` present for `CONFIG_OLPC_XO175_EC`.
