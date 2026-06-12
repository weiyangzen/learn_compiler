# Research: sources/linux/drivers/regulator/Kconfig

## Purpose
`Kconfig` defines the regulator subsystem configuration menu and all driver-specific symbols in this directory. It controls whether the generic regulator framework, helpers, event support, and individual regulator drivers are built in, modular, or omitted.

## Important APIs/Data Structures
- Top-level `menuconfig REGULATOR` enables voltage/current regulator support and selects `LINEAR_RANGES`.
- Core feature symbols include `REGULATOR_DEBUG`, `REGULATOR_FIXED_VOLTAGE`, `REGULATOR_VIRTUAL_CONSUMER`, `REGULATOR_USERSPACE_CONSUMER`, and `REGULATOR_NETLINK_EVENTS`.
- Driver symbols include the listed files' symbols: `REGULATOR_88PG86X`, `REGULATOR_88PM800`, `REGULATOR_88PM8607`, `REGULATOR_88PM886`, `REGULATOR_AAT2870`, and `REGULATOR_AB8500`.
- Each config entry encodes dependency and selection constraints such as `depends on I2C`, `depends on MFD_*`, or `select REGMAP_I2C`.

## Control Flow
Kconfig has no runtime control flow. At configuration time, enabling `REGULATOR` opens the submenu and makes individual regulator driver symbols available only when dependencies are met. The resolved symbols are later consumed by the regulator Makefile to select object files.

## Dependencies
Dependencies span buses (`I2C`, `SPI`, `SPMI`), MFD parent drivers, OF, architecture options, GPIO, thermal, power-supply, sound, and compile-test support. Several entries select regmap backends or helper libraries needed by their source files.

## Integration Points
The Makefile maps each `CONFIG_REGULATOR_*` symbol to objects. Parent MFD Kconfig symbols decide whether platform-child regulator drivers can even be selected. `REGULATOR_DEBUG` contributes `-DDEBUG` through the Makefile.

## Risks
Dependency mistakes can create build failures by compiling a driver without its parent MFD or regmap backend. There is a suspicious Makefile/Kconfig mismatch nearby: `REGULATOR_MT6316` is defined, but the Makefile line for `mt6316-regulator.o` is keyed to `CONFIG_REGULATOR_MT6315`. Broad menu size also increases the risk of stale help text or missing module-name notes.

## Test/Build Signals
Build signals are generated configuration coverage: `allyesconfig`, `allmodconfig`, and targeted configs for individual symbols should resolve dependencies and produce the expected objects. For this work item, enabling the six listed driver symbols should compile the corresponding source files when their dependencies are enabled.
