# Research: sources/linux/drivers/iio/light/Kconfig

## Purpose
This Kconfig menu defines build-time configuration symbols for IIO light, color, proximity, UV, and related optical sensor drivers. It controls which drivers can be built into the kernel or as modules and declares their subsystem dependencies.

## Important APIs/data structures
- The `menu "Light sensors"` block groups all light sensor configuration entries.
- Entries in this work item include `ACPI_ALS`, `ADJD_S311`, `ADUX1020`, `AL3000A`, `AL3010`, `AL3320A`, `APDS9160`, `APDS9300`, `APDS9306`, `APDS9960`, and `AS73211`.
- `depends on` gates platform requirements such as `ACPI` or `I2C`.
- `select` pulls in helper infrastructure such as `REGMAP_I2C`, `IIO_BUFFER`, `IIO_TRIGGERED_BUFFER`, `IIO_KFIFO_BUF`, and `IIO_GTS_HELPER`.
- Help text documents supported hardware and module names.

## Control flow
There is no runtime control flow. During kernel configuration, each symbol is offered when its dependencies are met. Selected symbols then cause the corresponding objects in `drivers/iio/light/Makefile` to be included in the build as built-in objects or modules.

## Dependencies
The file depends on the surrounding kernel Kconfig system and the symbols it references. For this group, ACPI ALS requires ACPI plus IIO buffer support; most chip drivers require I2C; regmap-based I2C drivers select `REGMAP_I2C`; APDS9306 selects the IIO gain-time-scale helper; triggered-buffer drivers select the appropriate IIO buffer infrastructure.

## Integration points
Each config symbol maps to an object line in `sources/linux/drivers/iio/light/Makefile`. The symbols also influence module names, driver availability in defconfigs, and whether helper libraries are built for drivers that rely on them.

## Risks
Missing `select` statements can produce link or compile failures when a driver uses helper APIs that are not enabled. Over-broad `select` usage can force unwanted subsystems into builds. The comment asks new entries to remain alphabetically ordered; order drift makes future maintenance harder and may cause duplicate or misplaced symbol definitions.

## Test/build signals
Configuration tests should verify that each listed symbol appears under the Light sensors menu, that `make olddefconfig` accepts valid built-in and module choices, and that enabling each symbol pulls in its matching object without unresolved helper symbols.
