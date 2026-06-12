# Research: sources/linux/drivers/phy/amlogic/Makefile

## Purpose

This Makefile maps Amlogic/Meson PHY Kconfig symbols to the corresponding driver object files.

## Important APIs/Data Structures

- HDMI TX support builds `phy-meson8-hdmi-tx.o`.
- USB2 families build `phy-meson8b-usb2.o`, `phy-meson-gxl-usb2.o`, and `phy-meson-g12a-usb2.o`.
- Combo and PCIe symbols build `phy-meson-g12a-usb3-pcie.o`, `phy-meson-axg-pcie.o`, and `phy-meson-axg-mipi-pcie-analog.o`.
- MIPI D-PHY symbols build `phy-meson-g12a-mipi-dphy-analog.o` and `phy-meson-axg-mipi-dphy.o`.

## Control Flow

- Kbuild evaluates each `obj-$(CONFIG_...)` line when the top-level PHY Makefile descends into `drivers/phy/amlogic`.
- Enabled symbols compile as built-in or modules according to their tristate value.

## Dependencies

- Symbols are defined in `drivers/phy/amlogic/Kconfig`.
- The top-level PHY Makefile includes `amlogic/` when `CONFIG_GENERIC_PHY` is enabled.
- Object names must match source files in the same directory.

## Integration Points

- This file is the build bridge between Meson PHY configuration and driver compilation.
- Module names follow the listed object filenames.

## Risks

- A Kconfig symbol without a matching Makefile entry produces a selectable option that builds no driver.
- Incorrect object names break targeted builds and randconfig coverage.
- Because traversal depends on `CONFIG_GENERIC_PHY`, Amlogic symbols should select or depend on generic PHY consistently.

## Test/Build Signals

- `make M=drivers/phy/amlogic` with selected symbols should build the listed objects.
- Enabling all Amlogic PHY options in a Meson or compile-test config should produce no missing-object errors.
