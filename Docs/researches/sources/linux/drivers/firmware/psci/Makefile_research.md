# Research: sources/linux/drivers/firmware/psci/Makefile

## Purpose
Builds PSCI firmware support and the optional PSCI checker.

## Important APIs/data structures
Rules are `obj-$(CONFIG_ARM_PSCI_FW) += psci.o` and `obj-$(CONFIG_ARM_PSCI_CHECKER) += psci_checker.o`.

## Control flow
Kbuild includes PSCI core and checker objects according to their config symbols.

## Dependencies
Depends on the PSCI Kconfig symbols and kernel kbuild.

## Integration points
Connects PSCI firmware code to the driver build; the source files themselves are outside this work item.

## Risks
This Makefile does not express ordering beyond object inclusion. Checker build depends on Kconfig guarding prerequisites.

## Test/build signals
Expected outputs are PSCI core code and optional checker object in enabled ARM PSCI builds.
