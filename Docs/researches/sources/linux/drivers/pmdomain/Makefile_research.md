# Research: sources/linux/drivers/pmdomain/Makefile

## Purpose
This Makefile wires the generic PM-domain core and vendor subdirectories into the kernel build.

## Important APIs/Data Structures
It unconditionally descends into vendor directories with `obj-y += <vendor>/` and builds the common `core.o` and `governor.o` objects.

## Control Flow
Kbuild visits each listed subdirectory and lets its Makefile decide which objects to build from Kconfig symbols. The common PM-domain core and governor are always part of this directory build when `drivers/pmdomain/` is reached.

## Dependencies
The Makefile depends on all listed subdirectories existing and each having a valid Makefile. Object selection in subdirectories depends on symbols defined by the corresponding Kconfig files.

## Integration Points
This is the build bridge between top-level driver compilation and the generic PM-domain framework plus vendor providers.

## Risks
Directory order can matter for built-in initcall link order in subtle cases. Removing `core.o` or `governor.o` would break generic PM-domain infrastructure. Adding a directory without Kconfig and Makefile support can create build failures.

## Test/Build Signals
Build allnoconfig, defconfig, and allyesconfig-style combinations with PM enabled and disabled. Verify selected provider symbols produce expected objects and that unselected vendor drivers do not link.
