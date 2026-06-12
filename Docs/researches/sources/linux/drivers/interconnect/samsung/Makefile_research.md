# Research: sources/linux/drivers/interconnect/samsung/Makefile

## Purpose
This Makefile connects the Samsung interconnect Kconfig option to the actual object built by kbuild. It defines the object composition for the Exynos generic interconnect driver.

## Important APIs/Data Structures
The relevant kbuild variables are `exynos-interconnect-objs := exynos.o` and `obj-$(CONFIG_INTERCONNECT_EXYNOS) += exynos-interconnect.o`. The first defines the objects linked into the composite module/object, and the second gates it on `CONFIG_INTERCONNECT_EXYNOS`.

## Control Flow
During kbuild, if `CONFIG_INTERCONNECT_EXYNOS` is enabled as built-in or module, kbuild compiles `exynos.o` and links it as `exynos-interconnect.o`. If the config is disabled, this directory contributes no Exynos interconnect object.

## Dependencies
The file depends on the Kconfig symbol defined in the same directory's `Kconfig`. It also depends on the existence of `exynos.c`, which supplies the implementation for the composite object.

## Integration Points
This is the build integration point between Kconfig and the driver source. It is reached through the parent interconnect Makefile when the Samsung directory is included by the broader driver build.

## Risks
The file is small, so the primary risks are naming drift and config mismatch. If `exynos.c`, `exynos-interconnect-objs`, or `CONFIG_INTERCONNECT_EXYNOS` are renamed without updating this file, the driver will not build. Since there is only one object, adding future Samsung interconnect sources would require updating the object list.

## Test/Build Signals
The clear signal is that `make` includes `drivers/interconnect/samsung/exynos.o` when `CONFIG_INTERCONNECT_EXYNOS` is enabled and omits it otherwise. Module builds should produce the expected `exynos-interconnect` artifact when configured as `m`.
