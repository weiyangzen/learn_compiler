# Research: sources/linux/drivers/hwspinlock/Makefile

## Purpose

This Makefile maps hardware spinlock Kconfig symbols to the core framework object and provider driver objects.

## Important APIs/data structures

The important build variables are `obj-$(CONFIG_HWSPINLOCK)` for `hwspinlock_core.o` and one `obj-$(CONFIG_HWSPINLOCK_*)` line per provider: OMAP, Qualcomm, Spreadtrum, STM32, and SUN6I.

## Control flow

During kbuild, enabled or modular Kconfig symbols expand into built-in or module object lists. The core object is included whenever `CONFIG_HWSPINLOCK` is enabled. Provider objects are compiled only when their matching provider symbols are enabled.

## Dependencies

Dependencies are declared in `Kconfig`; this file assumes those symbols are already valid. Provider source files all depend on the core's exported registration APIs and the internal header.

## Integration points

The object mapping ties `Kconfig` choices to the source files in the same directory. It ensures the core is available independently of any particular provider and that each SoC implementation can be built separately.

## Risks

Adding a provider in Kconfig without adding a Makefile line would create a selectable but unbuilt driver. Adding a Makefile line without a Kconfig symbol would make the object unreachable through normal configuration. Provider modules also depend on exported symbols from `hwspinlock_core.o`, so core configuration must remain consistent.

## Test/build signals

Build signals are visible in generated object lists and module artifacts. A useful check is enabling each `CONFIG_HWSPINLOCK_*` option and confirming the corresponding `.o` or `.ko` is produced.
