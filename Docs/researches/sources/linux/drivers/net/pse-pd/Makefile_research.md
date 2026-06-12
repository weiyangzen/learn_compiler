# Research: sources/linux/drivers/net/pse-pd/Makefile

## Purpose
This Makefile maps PSE Kconfig symbols to kernel objects. It builds the generic PSE core and optional controller drivers according to the configuration chosen in `Kconfig`.

## Important APIs/Data Structures
- `obj-$(CONFIG_PSE_CONTROLLER) += pse_core.o`
- `obj-$(CONFIG_PSE_REGULATOR) += pse_regulator.o`
- `obj-$(CONFIG_PSE_PD692X0) += pd692x0.o`
- `obj-$(CONFIG_PSE_SI3474) += si3474.o`
- `obj-$(CONFIG_PSE_TPS23881) += tps23881.o`

## Control Flow
There is no runtime control flow. Kbuild expands each `obj-$()` assignment into built-in or module objects depending on whether the corresponding Kconfig symbol is `y`, `m`, or unset.

## Dependencies
The file depends on Kbuild semantics and the symbols declared in the sibling Kconfig. Object dependencies are otherwise expressed in source includes and Kconfig dependencies, not in this Makefile.

## Integration Points
The Makefile is the bridge from PSE configuration to compiled source files. The chip driver objects depend at link/load time on exported symbols from `pse_core.o`, such as `devm_pse_controller_register()` and `devm_pse_irq_helper()`.

## Risks
If `PSE_CONTROLLER` is disabled, no core object is built and chip symbols should not be selectable because they live under the `if PSE_CONTROLLER` block. Adding future PSE drivers requires both Kconfig and Makefile updates or the driver will be configurable but not compiled, or compiled without a visible config entry.

## Test/Build Signals
Build verification is object-level: enabling each symbol should produce the matching object or module. A representative check is a kernel build with `CONFIG_PSE_CONTROLLER=y` plus one chip driver as `m`, confirming the chip module resolves PSE core exports.
