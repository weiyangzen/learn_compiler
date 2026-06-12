# Research: sources/linux/drivers/memory/samsung/Makefile

## Purpose
This Makefile wires Samsung memory-controller Kconfig symbols to the driver objects built in this directory.

## Important APIs and Data Structures
The key build mappings are `obj-$(CONFIG_EXYNOS5422_DMC) += exynos5422-dmc.o` and `obj-$(CONFIG_EXYNOS_SROM) += exynos-srom.o`. There are no runtime APIs or data structures in this file.

## Control Flow
Kernel build evaluation expands the two `obj-*` assignments after Kconfig resolution. If a symbol is `y`, the object is linked built-in; if `m` for the tristate DMC symbol, the object is built as a module; if unset, the object is omitted.

## Dependencies
The dependencies are inherited from `sources/linux/drivers/memory/samsung/Kconfig`. This Makefile assumes the corresponding source files are present in the same directory and that parent memory Makefiles descend into the Samsung subdirectory when appropriate.

## Integration Points
The file is the direct bridge between `CONFIG_EXYNOS5422_DMC`/`CONFIG_EXYNOS_SROM` and `exynos5422-dmc.c`/`exynos-srom.c`. It integrates with the kernel Kbuild system through standard `obj-$()` variables.

## Risks
Because there are no composite objects or shared helper objects, each source file must be self-contained for link purposes. If Kconfig allows a symbol in a build lacking required subsystems, link or compile errors surface at these object targets.

## Test and Build Signals
Useful signals are `make` output showing `drivers/memory/samsung/exynos5422-dmc.o` for `CONFIG_EXYNOS5422_DMC` and `drivers/memory/samsung/exynos-srom.o` for `CONFIG_EXYNOS_SROM`. There are no runtime signals in this file itself.
