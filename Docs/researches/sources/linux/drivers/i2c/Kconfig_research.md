# Research: sources/linux/drivers/i2c/Kconfig

## Purpose
This Kconfig file is the top-level configuration entry point for the Linux I2C subsystem. It enables the core `I2C` option, optional ACPI operation region support, userspace character device access, mux and address-translation helpers, SMBus helper protocols, algorithm drivers, hardware bus drivers, slave-mode support, and debug switches.

## Important APIs/Data Structures
The main symbols are `I2C`, `ACPI_I2C_OPREGION`, `I2C_BOARDINFO`, `I2C_CHARDEV`, `I2C_MUX`, `I2C_ATR`, `I2C_HELPER_AUTO`, `I2C_SMBUS`, `I2C_STUB`, `I2C_SLAVE`, `I2C_SLAVE_EEPROM`, `I2C_SLAVE_TESTUNIT`, and debug booleans for core, algorithm, and bus logging. `I2C` selects `RT_MUTEXES` and `IRQ_DOMAIN`, reflecting core locking and interrupt-domain requirements.

## Control Flow
Configuration starts with the `I2C` tristate. The rest of the subsystem is guarded by `if I2C`, so algorithm and bus menus are only visible when the core is enabled. The file sources `drivers/i2c/muxes/Kconfig`, `drivers/i2c/algos/Kconfig`, and `drivers/i2c/busses/Kconfig`, making this file the parent of the lower-level selections.

## Dependencies
`ACPI_I2C_OPREGION` depends on built-in `I2C=y` and `ACPI`. `I2C_STUB` depends on module builds. `I2C_DEBUG_BUS` depends on `HAS_IOMEM`. `I2C_SMBUS` is hidden when `I2C_HELPER_AUTO` is enabled, because helper selection is expected to happen automatically.

## Integration Points
The Makefile consumes these symbols to build `i2c-core`, `i2c-dev`, `i2c-mux`, `i2c-atr`, SMBus helpers, slave backends, and test stubs. Driver Kconfig files under `algos` and `busses` extend the menu from this root.

## Risks
Changing visibility or defaults can alter many configurations at once. In particular, weakening `I2C_HELPER_AUTO` or moving the sourced submenus can make existing bus drivers lose algorithm or SMBus helper modules. Debug options compile with `-DDEBUG`, so enabling them can change logging volume significantly.

## Test/Build Signals
Useful build signals are whether `CONFIG_I2C` produces `i2c-core`, whether `CONFIG_I2C_CHARDEV` produces `i2c-dev`, and whether selected submenus still appear under `menuconfig`. Build coverage should include `I2C=y`, `I2C=m`, `ACPI=y`, `I2C_SLAVE=y`, and debug combinations.
