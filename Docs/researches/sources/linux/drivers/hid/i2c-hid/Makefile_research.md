# Research: sources/linux/drivers/hid/i2c-hid/Makefile

## Purpose
This Makefile maps HID-over-I2C Kconfig symbols to kernel objects. It builds the common core object and conditionally includes ACPI, Open Firmware, Elan, Goodix, and DMI quirk support.

## Important APIs/Data Structures
- `obj-$(CONFIG_I2C_HID_CORE) += i2c-hid.o` builds the composite core object.
- `i2c-hid-objs = i2c-hid-core.o` makes `i2c-hid-core.o` the mandatory component of the composite.
- `i2c-hid-$(CONFIG_DMI) += i2c-hid-dmi-quirks.o` conditionally folds DMI quirks into the core object.
- `obj-$(CONFIG_I2C_HID_ACPI)`, `obj-$(CONFIG_I2C_HID_OF)`, `obj-$(CONFIG_I2C_HID_OF_ELAN)`, and `obj-$(CONFIG_I2C_HID_OF_GOODIX)` build the transport/front-end modules.

## Control Flow
Kbuild evaluates each `CONFIG_*` value. When the core is enabled, it links `i2c-hid.o` from its object list. If DMI support is enabled, DMI quirks are linked into that composite object. Each front-end symbol independently controls whether its corresponding object is built in or as a module.

## Dependencies
- Depends on Kconfig selecting compatible values for the listed `CONFIG_I2C_HID_*` and `CONFIG_DMI` symbols.
- The actual source files are expected to provide the symbols required by the core and front-end modules.

## Integration Points
- Consumes the configuration contract from `i2c-hid/Kconfig`.
- Produces the `i2c-hid`, `i2c-hid-acpi`, `i2c-hid-of`, `i2c-hid-of-elan`, and `i2c-hid-of-goodix` build artifacts referenced by the Kconfig help.

## Risks
- Omitting `i2c-hid-dmi-quirks.o` when DMI quirks are required would lose platform workarounds.
- Object naming must stay aligned with module names and Kconfig help text; mismatches can break module loading expectations.
- Front-end objects rely on the core being selected by Kconfig; Makefile-only changes cannot enforce that relationship.

## Test/Build Signals
- Build signal: each selected Kconfig symbol should result in exactly the expected object or composite object being built.
- Link signal: `i2c-hid.o` should include DMI quirks only when `CONFIG_DMI` is enabled.
- Packaging signal: module builds should produce names matching the Kconfig help text.
