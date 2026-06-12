# Research: sources/linux/drivers/sbus/char/Makefile

## Purpose
Maps SBUS/SPARC character-driver Kconfig symbols to their build objects.

## Important APIs/Data Structures
`bbc-objs := bbc_i2c.o bbc_envctrl.o` defines the composite BBC I2C/environment-control module. Object rules map `CONFIG_ENVCTRL`, `CONFIG_DISPLAY7SEG`, `CONFIG_OBP_FLASH`, `CONFIG_SUN_OPENPROMIO`, `CONFIG_TADPOLE_TS102_UCTRL`, `CONFIG_BBC_I2C`, and `CONFIG_ORACLE_DAX` to their respective objects.

## Control Flow
Kbuild compiles each object when its symbol is enabled. For `CONFIG_BBC_I2C`, it links `bbc_i2c.o` and `bbc_envctrl.o` together as `bbc.o`.

## Dependencies
Depends on the symbols defined in the local Kconfig and the listed source files in this directory.

## Integration Points
This file is the build bridge between the Kconfig menu and the platform/misc drivers that register user-visible character devices or SPARC platform drivers.

## Risks
The BBC pair must remain a composite object because `bbc_i2c.c` calls `bbc_envctrl_init` and `bbc_envctrl_cleanup`. Object-name drift or symbol mismatches would create missing drivers or unresolved references.

## Test/Build Signals
Build each Kconfig symbol as built-in and module where supported. Verify `CONFIG_BBC_I2C=m` produces one `bbc` module containing both low-level I2C and environment-control code.
