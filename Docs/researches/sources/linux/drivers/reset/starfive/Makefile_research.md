# Research: sources/linux/drivers/reset/starfive/Makefile

## Purpose
Maps StarFive reset Kconfig symbols to the shared and SoC-specific object files.

## Important APIs/Data Structures
Kbuild variables add `reset-starfive-jh71x0.o`, `reset-starfive-jh7100.o`, and `reset-starfive-jh7110.o` based on their `CONFIG_RESET_STARFIVE_*` symbols.

## Control Flow
When a SoC-specific driver is enabled, Kconfig selects the shared JH71x0 object, and this Makefile includes both in the build.

## Dependencies
Depends on the Kconfig symbols in the same directory and on the shared reset registration helper exported by `reset-starfive-jh71x0.o`.

## Integration Points
Integrates StarFive reset support into the drivers/reset build.

## Risks
If Kconfig selection is bypassed, SoC objects can miss the shared helper symbol. The Makefile itself has no fallback ordering logic beyond Kbuild object lists.

## Test/Build Signals
Build validation is successful link of JH7100 and JH7110 configurations with the shared helper included.
