# Research: sources/linux/drivers/input/tablet/Makefile

## Purpose
This Makefile maps tablet Kconfig symbols to the object files built for the input tablet subdirectory.

## Important APIs/Data Structures
The file uses standard kernel `obj-$(CONFIG_...) += object.o` rules for six drivers: `acecad.o`, `aiptek.o`, `hanwang.o`, `kbtab.o`, `pegasus_notetaker.o`, and `wacom_serial4.o`.

## Control Flow
Kbuild evaluates each `CONFIG_TABLET_*` symbol as built-in, module, or disabled. Enabled USB tablet options add their USB driver objects, while `CONFIG_TABLET_SERIAL_WACOM4` adds the serio-based Wacom serial object.

## Dependencies
The Makefile depends on the corresponding Kconfig symbols from `drivers/input/tablet/Kconfig` and on each listed source file providing module or built-in registration.

## Integration Points
It is the build bridge between menu configuration and driver source files. Module names derive from these object names unless overridden elsewhere.

## Risks
Spacing is mostly cosmetic, but symbol/object mismatches would silently omit a configured driver or compile the wrong implementation. Any source rename must be paired with a Makefile update.

## Test/Build Signals
Build signals are the presence of the expected object files in a configured build. Enabling each `CONFIG_TABLET_*` option should compile exactly its corresponding driver object.
