# Research: sources/linux/arch/arm/mach-zynq/Makefile

## Purpose
- Maps Kconfig selections onto the object files built for this ARM machine directory.
- It is the build manifest for this directory, compiling `obj-y				:= common.o slcr.o pm.o, obj-$(CONFIG_SMP)		+= headsmp.o platsmp.o` when the matching `CONFIG_*` symbols are enabled.

## Important APIs/Data Structures
- Build products are selected through `obj-y				:= common.o slcr.o pm.o, obj-$(CONFIG_SMP)		+= headsmp.o platsmp.o`.

## Control Flow
- The only control flow is build-time: Kbuild evaluates the `obj-*` assignments in order and emits the listed objects when their `CONFIG_*` guards resolve true.
- In this file that sequencing is visible as `obj-y				:= common.o slcr.o pm.o, obj-$(CONFIG_SMP)		+= headsmp.o platsmp.o`.

## Dependencies
- Its effective dependency surface is the `CONFIG_*` guards in the Kbuild lines rather than direct runtime linkage.

## Integration Points
- The file integrates with the rest of the platform through Kbuild inclusion via `obj-y				:= common.o slcr.o pm.o, obj-$(CONFIG_SMP)		+= headsmp.o platsmp.o`.

## Risks
- Small Kbuild mistakes here change the entire platform image shape; a missing object line typically fails only at link time or through missing runtime callbacks.

## Test/Build Signals
- Build inclusion is explicit in `obj-y				:= common.o slcr.o pm.o, obj-$(CONFIG_SMP)		+= headsmp.o platsmp.o`.
- The file does not embed a dedicated test harness; validation comes from successful compilation, boot on matching hardware, and whether its registered callbacks are exercised.
