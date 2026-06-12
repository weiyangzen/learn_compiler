# Research: sources/linux/drivers/memory/Makefile

## Purpose
This Makefile maps memory-controller Kconfig symbols to object files and subdirectories. It also defines the composite object and generated header dependency needed by the TI EMIF SRAM power-management support.

## Important APIs/Data Structures
The main build variables are `obj-$(CONFIG_...)` assignments for each driver object, `ti-emif-sram-objs` for a multi-object module/built-in target, the generated target `$(obj)/ti-emif-asm-offsets.h`, `targets`, and `clean-files`. The conditional `ifeq ($(CONFIG_DDR),y)` adds `of_memory.o` only when DDR support is built in and OF is enabled.

## Control Flow
Kbuild evaluates the object list according to configuration values. Driver objects such as `atmel-ebi.o`, `brcmstb_dpfe.o`, `brcmstb_memc.o`, and others are included when their symbols are `y` or `m`. Samsung and Tegra are delegated to subdirectory Makefiles. `ti-emif-sram.o` is built from `ti-emif-pm.o` and `ti-emif-sram-pm.o`; the assembly object depends on a generated offsets header derived from `emif-asm-offsets.s` through the `filechk` offsets rule.

## Dependencies
The Makefile depends on symbols defined in `drivers/memory/Kconfig` and subdirectory Kconfig files. It relies on standard Kbuild variables and rules, including composite object naming, generated target tracking, `FORCE`, `filechk`, and clean-file handling.

## Integration Points
This file is the build bridge between configuration and source files in `drivers/memory`. The `CONFIG_ATMEL_EBI` and `CONFIG_BRCMSTB_DPFE` lines are the direct build hooks for two source files in this work item. The generated TI EMIF offsets path integrates C-derived assembly offsets with SRAM PM assembly.

## Risks
Mismatch between Kconfig symbols and object names would silently omit drivers or produce build failures. The `of_memory.o` conditional only handles built-in DDR, so changing `DDR` tristate behavior would require reconsidering that logic. Generated header dependency ordering is important for parallel builds of TI EMIF SRAM support.

## Test/Build Signals
Build signals include successful `make drivers/memory/` style compilation under varied configs, correct module/built-in output for each symbol, Samsung/Tegra subdirectory descent, generation and cleanup of `ti-emif-asm-offsets.h`, and no stale generated-offset races under parallel Kbuild.
