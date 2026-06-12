# Research: sources/linux/drivers/extcon/Kconfig

## Purpose
This Kconfig file defines the external connector class and the selectable extcon provider drivers. It describes the core extcon facility and gates device-specific drivers for ADC jacks, GPIOs, Intel PMICs, Maxim MUICs, USB-C detectors, and other connector-detection chips.

## Important APIs and Data Structures
The primary symbol is `EXTCON`, a tristate enabling the extcon core. Subordinate tristate symbols include `EXTCON_ADC_JACK`, `EXTCON_AXP288`, `EXTCON_FSA9480`, `EXTCON_GPIO`, `EXTCON_INTEL_INT3496`, `EXTCON_INTEL_CHT_WC`, `EXTCON_INTEL_MRFLD`, `EXTCON_LC824206XA`, `EXTCON_MAX14577`, `EXTCON_MAX3355`, `EXTCON_MAX77693`, and additional drivers outside this work item.

## Control Flow
When `EXTCON` is enabled, the menu exposes driver-specific entries. Each entry constrains its driver to the required bus, MFD, GPIO, power-supply, USB role, ACPI, or architecture support. Several drivers select supporting subsystems such as `REGMAP_I2C`, `IRQ_DOMAIN`, `REGMAP_IRQ`, `USB_ROLE_SWITCH`, or `USB_COMMON`.

## Dependencies
Dependencies vary by driver: examples include `IIO` for ADC jack, `MFD_AXP20X && X86 && ACPI && IOSF_MBI` for AXP288, `I2C` for many MUIC chips, `POWER_SUPPLY` for charger-reporting drivers, and `GPIOLIB` for GPIO-based detectors.

## Integration Points
The symbols are consumed by `drivers/extcon/Makefile`, which builds the core and selected providers. They also reflect compile-time assumptions inside individual source files, such as USB role switch and power-supply integration.

## Risks
Incorrect dependency changes can expose drivers without required helper APIs or hide useful compile-test coverage. Drivers selecting role-switch or regmap helpers can increase cross-subsystem build coverage and must remain synchronized with source includes.

## Test and Build Signals
Build signals are object inclusion in `drivers/extcon/Makefile` and successful allyesconfig/allmodconfig coverage for selected dependencies. Runtime signals come from provider-specific probe logs and extcon class devices in sysfs.
