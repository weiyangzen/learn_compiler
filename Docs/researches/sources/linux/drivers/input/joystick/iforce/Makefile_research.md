# Research: sources/linux/drivers/input/joystick/iforce/Makefile

## Purpose
This Makefile defines the objects for the I-Force joystick and wheel driver family. It builds the shared force-feedback core and optional transport adapters according to Kconfig symbols.

## Important APIs/data structures
`obj-$(CONFIG_JOYSTICK_IFORCE) += iforce.o` creates the common composite object. `iforce-y` lists `iforce-ff.o`, `iforce-main.o`, and `iforce-packets.o`. USB and RS232 transports are separate objects keyed by `CONFIG_JOYSTICK_IFORCE_USB` and `CONFIG_JOYSTICK_IFORCE_232`.

## Control flow
Kbuild first decides whether the common `iforce.o` is built. If so, it links the three shared implementation objects into that module/built-in object. The transport selections independently add `iforce-usb.o` and/or `iforce-serio.o`.

## Dependencies
The file depends on the Kbuild system and Kconfig values from `iforce/Kconfig`. It assumes the common exported symbols in `iforce-main.c` and `iforce-packets.c` are available to transport modules when built as modules.

## Integration points
This is the build link between the iforce source files and the wider joystick Makefile/Kconfig tree. It shapes module boundaries: common FF logic is in `iforce`, while USB and serio are transport modules.

## Risks
Separate transport objects mean symbol export and module dependency metadata must remain correct. Adding new shared source files requires updating `iforce-y`; adding a new transport requires both Kconfig and Makefile updates.

## Test/build signals
Build matrix signals are object creation for `iforce.o`, `iforce-serio.o`, and `iforce-usb.o` under their respective symbols, plus successful module loading order when transports reference common exported functions.
