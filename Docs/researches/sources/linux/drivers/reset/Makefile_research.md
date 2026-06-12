# Research: sources/linux/drivers/reset/Makefile

## Purpose
This Makefile wires the reset subsystem objects into the kernel build. It always builds the generic reset core and descends into vendor subdirectories, then conditionally builds each provider object according to Kconfig symbols.

## Important APIs/data structures
The primary data is the list of `obj-y` and `obj-$(CONFIG_...)` assignments. `core.o` is unconditional. Subdirectories `amlogic/`, `hisilicon/`, `spacemit/`, `starfive/`, `sti/`, and `tegra/` are always visited. Driver object mappings include `CONFIG_RESET_GPIO` to `reset-gpio.o`, `CONFIG_RESET_K230` to `reset-k230.o`, and `CONFIG_RESET_QCOM_AOSS` to `reset-qcom-aoss.o`.

## Control flow
Kbuild evaluates each object assignment after Kconfig resolution. Built-in symbols add objects to built-in kernel output; module symbols build loadable reset provider modules where the Kconfig symbol is tristate.

## Dependencies
The Makefile depends on the Kconfig symbols defined in `drivers/reset/Kconfig` and vendor Kconfig files. It does not express hardware dependencies itself.

## Integration points
It integrates generic framework code with provider drivers and vendor subdirectories. Source files in this work item are reached through entries in this Makefile or its Amlogic/Hisilicon child Makefiles.

## Risks
A missing object mapping leaves a selectable driver unbuilt. A stale mapping can try to build removed source. Always descending into subdirectories means child Makefiles must keep their own symbols correct.

## Test/build signals
The strongest build signal is whether each selected `CONFIG_RESET_*` symbol produces exactly the intended object. `core.o` should be present whenever the reset directory participates in the build.
