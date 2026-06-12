# Research: sources/linux/drivers/reset/starfive/Kconfig

## Purpose
Defines reset-controller configuration symbols for StarFive JH71x0 SoCs.

## Important APIs/Data Structures
`RESET_STARFIVE_JH71X0` is a shared bool helper. `RESET_STARFIVE_JH7100` and `RESET_STARFIVE_JH7110` enable SoC-specific drivers and select the shared helper.

## Control Flow
JH7100 is visible for `ARCH_STARFIVE` or compile testing and defaults on StarFive builds. JH7110 depends on the JH7110 system clock driver, selects auxiliary bus, and defaults on StarFive builds.

## Dependencies
Depends on StarFive architecture or compile testing for JH7100 and on `CLK_STARFIVE_JH7110_SYS` for JH7110.

## Integration Points
The symbols drive object inclusion in the StarFive reset Makefile and ensure the shared JH71x0 reset core is built when a SoC driver is selected.

## Risks
JH7110 reset support cannot be built without the clock driver that creates its auxiliary devices. The shared symbol is hidden and not intended for standalone selection.

## Test/Build Signals
Kconfig validation should show JH7100/JH7110 selecting `RESET_STARFIVE_JH71X0`, with JH7110 also selecting `AUXILIARY_BUS`.
