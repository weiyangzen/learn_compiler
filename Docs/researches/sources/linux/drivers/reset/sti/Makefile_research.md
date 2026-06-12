# Research: sources/linux/drivers/reset/sti/Makefile

## Purpose
Builds the STiH407 reset descriptor and syscfg helper objects when STiH407 reset support is enabled.

## Important APIs/Data Structures
The Makefile adds `reset-stih407.o reset-syscfg.o` to `obj-$(CONFIG_STIH407_RESET)`.

## Control Flow
Kbuild compiles both files together for the single Kconfig symbol, ensuring the descriptor file can call `syscfg_reset_probe()`.

## Dependencies
Depends on `CONFIG_STIH407_RESET` from the directory Kconfig.

## Integration Points
Integrates the ST reset syscfg framework into the drivers/reset build.

## Risks
Both objects are built as a unit; there is no separate symbol for the reusable syscfg helper.

## Test/Build Signals
Build validation is successful linking of `reset-stih407.o` with `reset-syscfg.o`.
