# Research: sources/linux/drivers/pinctrl/berlin/Makefile

## Purpose
This Makefile maps Berlin-family Kconfig symbols to the common and SoC-specific pinctrl object files. It ensures the shared `berlin.o` core is always linked when the directory is entered and conditionally links each chip descriptor driver.

## Important APIs/Data Structures
The build variables are `obj-y` for `berlin.o` and `obj-$(CONFIG_PINCTRL_*)` entries for `berlin-bg2.o`, `berlin-bg2cd.o`, `berlin-bg2q.o`, `berlin-bg4ct.o`, and `pinctrl-as370.o`.

## Control Flow
Kbuild evaluates this file after Kconfig has selected the relevant symbols. The unconditional `obj-y += berlin.o` supplies the shared probe and mux implementation, while the conditional entries add the platform drivers containing descriptor tables and compatible strings.

## Dependencies
This file depends on the Berlin Kconfig symbols and Kbuild semantics. It assumes `berlin.o` is safe to link whenever the directory is built because the visible SoC options select the hidden common core.

## Integration Points
Each object listed here corresponds to one of the Berlin source files in the work item. The SoC objects depend on `berlin.o` for `berlin_pinctrl_probe()` or `berlin_pinctrl_probe_regmap()`.

## Risks
An omitted object entry would make a Kconfig option ineffective. Conversely, the unconditional common object means build errors in `berlin.c` affect all Berlin pinctrl selections. Renaming source files requires synchronized Makefile updates.

## Test/Build Signals
A configured build should show `berlin.o` plus exactly the selected SoC objects. `make drivers/pinctrl/berlin/` or a kernel build with each `CONFIG_PINCTRL_BERLIN_*` option is the direct validation path.
