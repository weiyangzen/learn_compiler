# Research: sources/linux/drivers/w1/slaves/Kconfig

## Purpose
`slaves/Kconfig` defines the selectable 1-Wire slave family drivers. It maps user-visible configuration symbols to thermal sensors, ROM-only devices, switches, counters, EEPROMs, fuel gauges, and the DS28E17 I2C bridge.

## Important APIs/data structures
- `config W1_SLAVE_*` symbols select which slave family drivers are compiled.
- `W1_SLAVE_DS2408_READBACK`: optional read-back validation for DS2408 output writes.
- `W1_SLAVE_DS2433_CRC`: optional CRC-protected cached access mode for DS2433.
- `select CRC16`: used by drivers that validate CRC16 on wire data.
- `depends on I2C`: required for the DS28E17 bridge.

## Control flow
- The menu is entered as `"1-wire Slaves"`.
- Each tristate option controls a corresponding object in `slaves/Makefile`.
- Boolean sub-options are visible only when their parent driver is enabled.
- Dependency and selection lines pull in CRC16 or I2C support where needed.

## Dependencies
- The surrounding w1 Kconfig includes this menu.
- Makefile entries consume the same `CONFIG_W1_SLAVE_*` symbols.
- CRC16 is needed for DS2406, DS2423, DS2433 CRC mode, DS250x, DS28E04, and DS28E17.
- I2C support is mandatory for DS28E17 because it registers an I2C adapter.

## Integration points
- Determines which `module_w1_family()` or manual `w1_register_family()` modules are available for runtime family matching.
- Controls feature macros compiled into individual drivers, especially DS2408 and DS2433 behavior.
- User choices affect module aliases such as `w1-family-0x28` being available for autoload.

## Risks
- Enabling a family without suitable hardware is usually harmless but may add module footprint and autoload paths.
- Disabling CRC-related options can change runtime semantics: DS2433 may allow unprotected direct reads/writes instead of block CRC validation.
- DS28E17 depends on I2C; missing that dependency would leave bridge code unbuildable.

## Test/build signals
- Configuration symbols should produce matching objects in `slaves/Makefile`.
- `select CRC16` and `depends on I2C` are build-time signals for required subsystems.
- Menu visibility confirms integration with the parent w1 configuration.
