# Research: sources/linux/drivers/staging/vme_user/Makefile

## Purpose
This Makefile builds the staging VME framework and selected VME bridge/device drivers. It maps Kconfig symbols to their corresponding object files.

## Important APIs/Data Structures
The object rules are `obj-$(CONFIG_VME_BUS) += vme.o`, `obj-$(CONFIG_VME_USER) += vme_user.o`, `obj-$(CONFIG_VME_TSI148) += vme_tsi148.o`, and `obj-$(CONFIG_VME_FAKE) += vme_fake.o`.

## Control Flow
Kbuild evaluates each conditional object assignment based on configuration. The core framework object is included when `VME_BUS` is enabled; optional bridge and user objects are included according to their own tristate settings.

## Dependencies
The Makefile depends on symbols defined in the local Kconfig file. Source-level dependencies are implied by the VME bus framework and driver files, but this Makefile does not add extra compiler flags or composite object groups.

## Integration Points
It is the build integration point for the VME framework (`vme.o`), user-space access driver (`vme_user.o`), TSI148 bridge (`vme_tsi148.o`), and fake bridge (`vme_fake.o`). The local Kconfig controls when these entries are active.

## Risks
If a child driver is selected without the core support being linked in a compatible mode, unresolved symbols could occur, so Kconfig gating is important. The file is simple and has no per-object options, so any special compile requirements must be handled in source or broader build files.

## Test/Build Signals
Build validation is successful compilation/linking of configured VME objects. Useful configurations include framework-only, framework plus fake bridge, framework plus TSI148 bridge, and framework plus `vme_user` as built-in and module builds.
