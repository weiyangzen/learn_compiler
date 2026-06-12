# Research: sources/linux/drivers/platform/x86/x86-android-tablets/Makefile

## Purpose
Builds the x86 Android tablet fixups driver and an associated Vexia EC driver when `CONFIG_X86_ANDROID_TABLETS` is enabled.

## Important APIs/Data Structures
Adds `vexia_atla10_ec.o` and `x86-android-tablets.o` under the same Kconfig symbol. The composite object links `core.o`, `dmi.o`, `shared-psy-info.o`, and board files `acer.o`, `asus.o`, `lenovo.o`, and `other.o`.

## Control Flow
kbuild compiles all listed objects when the symbol is enabled, linking board descriptor definitions with the DMI table and the core instantiation logic.

## Dependencies
Relies on Kconfig to provide subsystem dependencies. `dmi.o` references board info objects defined in the listed board files and other board files outside this work item.

## Integration Points
Connects the board descriptor inventory to the core runtime platform bundle. The Vexia EC object is built alongside the generic fixup module for supported boards.

## Risks
Adding a DMI entry without linking the corresponding board object causes unresolved symbols. Removing a board object from this list can break existing DMI entries.

## Test/Build Signals
Successful build should link `x86-android-tablets.o` with all board descriptors referenced by `dmi.c`. Module builds should generate the fixup module and Vexia EC module/object as configured.
