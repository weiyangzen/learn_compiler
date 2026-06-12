# Research: sources/linux/drivers/phy/canaan/Kconfig

## Purpose

This Kconfig file defines the Canaan PHY driver menu entry for the K230 USB 2.0 PHY controller. It allows the `phy-k230-usb.c` driver to be built in or as a module when the target platform and OF dependencies are available.

## Important APIs and Data Structures

- `config PHY_CANAAN_USB` is a tristate kernel configuration symbol.
- The symbol depends on `(ARCH_CANAAN || COMPILE_TEST) && OF`.
- It selects `GENERIC_PHY`, which is required by the USB PHY provider implemented in the C file.

## Control Flow

Kconfig evaluation exposes the prompt `Canaan USB2 PHY Driver` when its dependencies are satisfied. If selected as built-in or module, the symbol is propagated to the Makefile as `CONFIG_PHY_CANAAN_USB`, which controls compilation of `phy-k230-usb.o`.

## Dependencies

The entry is platform-gated by `ARCH_CANAAN`, but still available under `COMPILE_TEST`. Device tree support is mandatory because the driver is matched and instantiated from OF data.

## Integration Points

The Makefile in the same directory consumes `CONFIG_PHY_CANAAN_USB`. The selected `GENERIC_PHY` dependency aligns this driver with Linux PHY consumers through `devm_phy_create()` and `devm_of_phy_provider_register()`.

## Risks

If `OF` is not enabled, the option is hidden even though the driver source is otherwise small. If `GENERIC_PHY` selection changes or is removed, the C file will no longer have the necessary generic PHY interfaces.

## Test and Build Signals

Build signal: with `ARCH_CANAAN=y` or `COMPILE_TEST=y` and `OF=y`, `PHY_CANAAN_USB=m` should produce `drivers/phy/canaan/phy-k230-usb.ko`; `PHY_CANAAN_USB=y` should link it into the kernel image. Menu visibility and dependency propagation are the primary tests for this file.
