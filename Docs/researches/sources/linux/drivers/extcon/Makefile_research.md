# Research: sources/linux/drivers/extcon/Makefile

## Purpose
This Makefile maps extcon Kconfig symbols to the extcon core object and individual provider driver objects.

## Important APIs and Data Structures
`extcon-core-objs` combines `extcon.o` and `devres.o` into `extcon-core.o`. Each `obj-$(CONFIG_EXTCON_...)` line maps one provider Kconfig symbol to its driver object, including the files in this work item.

## Control Flow
When `CONFIG_EXTCON` is enabled, the core class and devres helpers are built. Each selected provider symbol appends its corresponding object, such as `extcon-adc-jack.o`, `extcon-axp288.o`, `extcon-fsa9480.o`, or `extcon-max77693.o`.

## Dependencies
The Makefile depends on Kbuild and the Kconfig dependency logic in `drivers/extcon/Kconfig`. It does not enforce bus or helper dependencies itself.

## Integration Points
This is the build integration point between extcon Kconfig and the source files. The core object exports APIs used by all provider drivers and by other subsystems.

## Risks
Object names must remain synchronized with source filenames and Kconfig symbols. A missing object line makes a Kconfig option ineffective; an incorrect core object composition can remove exported devm helper APIs.

## Test and Build Signals
Successful build signals include `extcon-core.o` containing both `extcon.o` and `devres.o`, and provider objects appearing only when their `CONFIG_EXTCON_*` symbols are enabled.
