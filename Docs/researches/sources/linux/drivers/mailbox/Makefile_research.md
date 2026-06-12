# Research: sources/linux/drivers/mailbox/Makefile

## Purpose
`drivers/mailbox/Makefile` maps mailbox Kconfig symbols to object files. It is the build integration point for the mailbox core, test client, and platform controller drivers.

## Important APIs/Data Structures
The file uses kernel `obj-$(CONFIG_...) += ...` assignments. Relevant entries are `obj-$(CONFIG_MAILBOX) += mailbox.o`, `obj-$(CONFIG_ARM_MHU) += arm_mhu.o arm_mhu_db.o`, and `obj-$(CONFIG_ARM_MHU_V2) += arm_mhuv2.o`.

## Control Flow
Kbuild evaluates each `obj-*` variable based on configuration. Built-in selections link objects into the kernel; module selections build loadable modules where supported. No runtime code exists in this file.

## Dependencies
The Makefile depends on the symbol definitions in `drivers/mailbox/Kconfig` and on corresponding source files existing in the same directory.

## Integration Points
`ARM_MHU` intentionally builds both the base ARM MHU driver and the doorbell variant from this subset. `ARM_MHU_V2` builds the MHUv2 driver separately. The top-level `MAILBOX` symbol builds the common mailbox framework object used by all controllers.

## Risks
Incorrect symbol-to-object mapping can silently omit a driver or build it under the wrong option. Because `ARM_MHU` includes both `arm_mhu.o` and `arm_mhu_db.o`, configuration users get both compatible variants together; this must match Kconfig help and module expectations.

## Test/Build Signals
Configuration tests should verify `CONFIG_ARM_MHU` emits both object paths and `CONFIG_ARM_MHU_V2` emits `arm_mhuv2.o`. A full mailbox build should compile all selected objects without unresolved mailbox core symbols.
