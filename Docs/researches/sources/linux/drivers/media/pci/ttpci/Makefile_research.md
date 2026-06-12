# Research: sources/linux/drivers/media/pci/ttpci/Makefile

## Purpose
This Makefile builds the TTPci/SAA7146 budget DVB driver objects selected by the local Kconfig symbols and adds include paths for DVB frontend, tuner, and common media headers.

## Important APIs and Data Structures
Object mappings are direct: `CONFIG_DVB_BUDGET_CORE` builds `budget-core.o`, `CONFIG_DVB_BUDGET` builds `budget.o`, `CONFIG_DVB_BUDGET_AV` builds `budget-av.o`, and `CONFIG_DVB_BUDGET_CI` builds `budget-ci.o`.

`ccflags-y` adds `drivers/media/dvb-frontends/`, `drivers/media/tuners`, and `drivers/media/common` include paths relative to `$(srctree)`.

## Control Flow
There is no runtime control flow. Kbuild evaluates the `obj-$(CONFIG_...)` assignments and compiles the matching objects into the kernel or as modules.

## Dependencies
The file depends on Kconfig symbols defined in the adjacent Kconfig file. The include paths support headers included by `budget-av.c`, `budget-ci.c`, and related budget sources.

## Integration Points
It connects configuration symbols to source files. `budget-av.c` and `budget-ci.c` rely on the added include directories for frontend and tuner headers such as STV, TDA, STB, LNBP, and DVB PLL interfaces.

## Risks
Removing include paths can break local quoted includes even if the C source is unchanged. Adding an object without a matching Kconfig symbol or vice versa would make code unreachable or unbuildable. The Makefile assumes the source tree layout used by the media subsystem.

## Test and Build Signals
Build tests should verify each Kconfig symbol includes the expected object. Module builds should produce `budget-core`, `budget`, `budget-av`, and `budget-ci` where selected. Include-path issues surface as missing frontend/tuner header errors.
