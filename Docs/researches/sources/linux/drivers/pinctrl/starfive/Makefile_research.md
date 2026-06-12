# Research: sources/linux/drivers/pinctrl/starfive/Makefile

## Purpose
This Makefile maps StarFive pinctrl Kconfig symbols to object files.

## Important APIs/Data Structures
The object mappings are direct: `CONFIG_PINCTRL_STARFIVE_JH7100` builds `pinctrl-starfive-jh7100.o`; `CONFIG_PINCTRL_STARFIVE_JH7110` builds the shared `pinctrl-starfive-jh7110.o`; `CONFIG_PINCTRL_STARFIVE_JH7110_SYS` and `CONFIG_PINCTRL_STARFIVE_JH7110_AON` build their respective instance drivers.

## Control Flow
There is no runtime flow. Kbuild evaluates the `obj-$(CONFIG_...)` assignments and includes objects as built-in or module objects according to each symbol's value.

## Dependencies
The file depends on symbol relationships from `Kconfig`, particularly SYS/AON selecting the hidden shared JH7110 core. Source-level dependencies are visible in the instance drivers including `pinctrl-starfive-jh7110.h` and calling exported core functions.

## Integration Points
The Makefile is the build integration layer between Kconfig and the C implementation. Correct operation requires the shared JH7110 object to be linked whenever the SYS or AON object references `jh7110_pinctrl_probe`, `jh7110_set_gpiomux`, `jh7110_from_irq_desc`, or `jh7110_pinctrl_pm_ops`.

## Risks
The shared core is controlled by a separate symbol, so Kconfig must continue to select it for every JH7110 instance. Adding a new JH7110 instance without selecting `PINCTRL_STARFIVE_JH7110` would produce unresolved symbols.

## Test/Build Signals
Build tests should verify each Kconfig combination links successfully. In module builds, inspect that the shared JH7110 object is packaged consistently with the SYS/AON modules that use its exported symbols.
