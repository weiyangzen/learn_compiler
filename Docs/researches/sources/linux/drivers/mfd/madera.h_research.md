# Research: sources/linux/drivers/mfd/madera.h

## Purpose
`madera.h` is the private interface shared by Madera core and bus frontend files. It declares common PM/OF symbols, core init/exit functions, type-name lookup, chip-specific regmap configs, and patch hooks.

## Important APIs/Data Structures
The header forward-declares `struct madera` and exposes `madera_pm_ops`, `madera_of_match`, `madera_dev_init()`, `madera_dev_exit()`, and `madera_name_from_type()`. It also declares I2C/SPI 16-bit and 32-bit regmap configs plus patch functions for CS47L15, CS47L35, CS47L85, CS47L90, and CS47L92 families.

## Control Flow
The file contains declarations only. Its control-flow role is to let `madera-i2c.c` and `madera-spi.c` select bus regmaps and then call into `madera-core.c`, while the core can call chip patch routines implemented elsewhere.

## Dependencies
It includes OF and PM headers and relies on public Madera type definitions from files that include `<linux/mfd/madera/core.h>` before or around this header.

## Integration Points
This is the compile-time link between bus adapters, the shared core, and chip-specific register-table/patch objects. Any new Madera family would need declarations here plus matching core/frontend switch entries.

## Risks
Because symbols are declared unconditionally, Kconfig/linkage must ensure referenced regmap configs and patch functions exist whenever corresponding code paths are enabled. Mismatched declarations would fail at build time.

## Test/Build Signals
Build signals are the strongest validation: all Madera frontend/core objects must link against the declared symbols for enabled chip families.
