# Research: sources/linux/drivers/hid/i2c-hid/Kconfig

## Purpose
This Kconfig file defines the build-time configuration menu for HID-over-I2C support. It separates the shared I2C HID core from ACPI, Open Firmware, Elan, and Goodix transport/front-end drivers.

## Important APIs/Data Structures
- `menuconfig I2C_HID` is the top-level tristate gated by `I2C` and defaults to `y`.
- `I2C_HID_ACPI` enables the ACPI transport driver and selects `I2C_HID_CORE`.
- `I2C_HID_OF` enables the generic Open Firmware or manually instantiated I2C HID client driver and selects `I2C_HID_CORE`.
- `I2C_HID_OF_ELAN` and `I2C_HID_OF_GOODIX` enable specialized OF drivers for Elan and Goodix devices and select the core.
- `I2C_HID_CORE` is an internal tristate with the same DRM dependency constraint used by all front ends.

## Control Flow
Configuration starts with the user selecting `I2C_HID`. If enabled, the subordinate front-end options become visible. Selecting any transport/front-end option selects the shared core. The `depends on DRM || !DRM` constraint prevents built-in I2C HID pieces from depending on DRM code that is only available as a module, because the core needs to call panel code.

## Dependencies
- Top-level support depends on the kernel I2C subsystem.
- ACPI support additionally depends on `ACPI`.
- OF Elan and Goodix variants depend on `OF`.
- All front ends and the core carry the DRM built-in/module compatibility dependency.

## Integration Points
- Drives the object selection in the adjacent Makefile.
- The help text defines expected module names such as `i2c-hid-acpi`, `i2c-hid-of`, `i2c-hid-of-elan`, and `i2c-hid-of-goodix`.
- Enables HID-over-I2C keyboards, touchpads, touchscreens, and other HID devices on ACPI and OF systems.

## Risks
- Incorrect dependency settings can produce invalid built-in/module combinations with DRM or panel code.
- Since `I2C_HID` defaults to enabled, platform-specific front ends need precise dependencies to avoid unsuitable builds.
- The generic OF option intentionally lacks `depends on OF`, so manually instantiated clients can bind; changing that would alter board-file support.

## Test/Build Signals
- Build signal: selecting a front-end should select and build `I2C_HID_CORE`.
- Configuration signal: ACPI, OF, Elan, and Goodix options should only be visible or selectable under their declared dependencies.
- Module signal: selected tristate values should produce the module names documented in the help text.
