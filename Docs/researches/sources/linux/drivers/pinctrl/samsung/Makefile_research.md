# Research: sources/linux/drivers/pinctrl/samsung/Makefile

## Purpose
This Makefile selects Samsung pinctrl object files according to the Kconfig symbols defined for the common Samsung core, Exynos support, ARM-specific Exynos helpers, ARM64-specific Exynos helpers, and S3C64XX support.

## Important APIs/data structures
The key build assignments are `obj-$(CONFIG_PINCTRL_SAMSUNG) += pinctrl-samsung.o`, `obj-$(CONFIG_PINCTRL_EXYNOS) += pinctrl-exynos.o`, `obj-$(CONFIG_PINCTRL_EXYNOS_ARM) += pinctrl-exynos-arm.o`, `obj-$(CONFIG_PINCTRL_EXYNOS_ARM64) += pinctrl-exynos-arm64.o`, and `obj-$(CONFIG_PINCTRL_S3C64XX) += pinctrl-s3c64xx.o`.

## Control flow
During kbuild evaluation, each enabled `CONFIG_` symbol appends its matching object to this directory's object list. The common Samsung object is selected when any family symbol selects `PINCTRL_SAMSUNG`. Exynos builds add the shared Exynos object, and architecture-specific Exynos symbols add ARMv7 or ARMv8 helper objects. S3C64XX builds add its family-specific object.

## Dependencies
This file depends on Kconfig to enforce architecture and subsystem requirements. It assumes the listed source files exist in the same directory and that enabled combinations supply the common Samsung object before family objects need its symbols.

## Integration points
The Makefile is the build-side bridge from Samsung pinctrl Kconfig choices to compiled driver objects. It integrates with parent pinctrl Makefiles that descend into the Samsung directory and with source files such as `pinctrl-samsung.c`, `pinctrl-exynos.c`, `pinctrl-exynos-arm.c`, `pinctrl-exynos-arm64.c`, and `pinctrl-s3c64xx.c`.

## Risks
If Kconfig selects an architecture-specific symbol without the corresponding common or family symbol, objects may miss shared symbols. If source files are renamed or split, this Makefile must be updated in lockstep. Since object inclusion is purely symbol-driven, dependency mistakes are surfaced as build failures rather than runtime errors.

## Test/build signals
Build tests should confirm that enabling `CONFIG_PINCTRL_SAMSUNG` compiles `pinctrl-samsung.o`, enabling `CONFIG_PINCTRL_EXYNOS` compiles `pinctrl-exynos.o`, ARM and ARM64 Exynos configurations add their respective helper objects, and `CONFIG_PINCTRL_S3C64XX` compiles `pinctrl-s3c64xx.o`.
