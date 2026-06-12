# Research: sources/linux/drivers/hwmon/pmbus/Makefile

## Purpose
This Makefile maps PMBus Kconfig symbols to the PMBus core, generic PMBus driver, and chip-specific PMBus driver objects.

## Important APIs/Data Structures
- `obj-$(CONFIG_PMBUS) += pmbus_core.o` builds the common PMBus framework.
- `obj-$(CONFIG_SENSORS_PMBUS) += pmbus.o` builds the generic device driver.
- The listed work-item drivers map directly, for example `CONFIG_SENSORS_ACBEL_FSG032` to `acbel-fsg032.o`, `CONFIG_SENSORS_ADM1266` to `adm1266.o`, `CONFIG_SENSORS_ADM1275` to `adm1275.o`, and `CONFIG_SENSORS_INA233` to `ina233.o`.

## Control Flow
There is no runtime control flow. During Kbuild, each enabled or modular symbol contributes its corresponding object to the build.

## Dependencies
- Driven by `sources/linux/drivers/hwmon/pmbus/Kconfig`.
- Every chip-specific object depends on the PMBus core interfaces declared in PMBus headers.

## Integration Points
- This is the build-time integration layer that makes chip-specific drivers available to I2C/module probing.
- Object names must match module names documented in Kconfig help and source-level `module_i2c_driver()` declarations.

## Risks
- Duplicate or misplaced object entries can cause unexpected link behavior; the listed file contains `crps.o` near the selected drivers and again at the end.
- Missing entries silently prevent configured drivers from building.
- Renames must update Kconfig help, Makefile object names, source filenames, and module metadata together.

## Test/Build Signals
- Build checks should enable each listed `CONFIG_SENSORS_*` symbol and verify the expected object or module is emitted.
- `CONFIG_PMBUS` must always build `pmbus_core.o` before chip drivers can link against PMBus helpers.
