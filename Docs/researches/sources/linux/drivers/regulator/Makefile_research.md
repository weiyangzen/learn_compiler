# Research: sources/linux/drivers/regulator/Makefile

## Purpose
The regulator Makefile maps Kconfig symbols to regulator framework and driver object files. It is the build-system link between `drivers/regulator/Kconfig` choices and compiled kernel or module objects.

## Important APIs/Data Structures
- Core objects: `core.o`, `dummy.o`, `fixed-helper.o`, `helpers.o`, `devres.o`, and `irq_helpers.o` build when `CONFIG_REGULATOR` is enabled.
- Shared optional objects: `event.o` under netlink events and `of_regulator.o` under `CONFIG_OF`.
- Driver mappings include this work item's files: `88pg86x.o`, `88pm800-regulator.o`, `88pm8607.o`, `88pm886-regulator.o`, `aat2870-regulator.o`, and `ab8500-ext.o ab8500.o`.
- `ccflags-$(CONFIG_REGULATOR_DEBUG) += -DDEBUG` enables debug compilation.

## Control Flow
There is no runtime control flow. Kbuild expands `obj-$(CONFIG_*)` assignments based on resolved configuration values. `y` links objects into built-in code, `m` builds modules, and unset symbols omit the objects.

## Dependencies
This file depends on Kconfig for symbol definitions and on the presence of corresponding source files in the directory. It assumes parent subsystems and regmap/MFD dependencies were enforced before object selection.

## Integration Points
Each regulator driver source relies on the Makefile entry to be compiled. `CONFIG_REGULATOR_AB8500` builds both `ab8500-ext.o` and `ab8500.o`, so the external regulator driver is coupled to the main AB8500 regulator object at build time.

## Risks
Wrong symbol-to-object mappings silently omit drivers or compile the wrong files. The `mt6316-regulator.o` line is keyed to `CONFIG_REGULATOR_MT6315` even though Kconfig defines `REGULATOR_MT6316`, which looks like a build selection bug. Multi-object symbols like AB8500 can pull in more code than a reader expects from a single Kconfig option.

## Test/Build Signals
Build verification is mostly configuration-based: enabling a symbol should produce its object or module. For this subset, targeted builds should show `88pg86x.o`, `88pm800-regulator.o`, `88pm8607.o`, `88pm886-regulator.o`, `aat2870-regulator.o`, and `ab8500-ext.o` in the build plan.
