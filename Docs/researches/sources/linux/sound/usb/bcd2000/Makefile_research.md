# Research: sources/linux/sound/usb/bcd2000/Makefile

## Purpose
Defines the Behringer BCD2000 ALSA USB MIDI driver build target.

## Important APIs/data structures
Maps `obj-$(CONFIG_SND_BCD2000)` to `snd-bcd2000.o` and composes it from `bcd2000.o`.

## Control flow
Kbuild enters this directory from the parent USB Makefile and links the object when `SND_BCD2000` is enabled.

## Dependencies
Depends on `CONFIG_SND_BCD2000`, selected `SND_RAWMIDI`, and the single implementation file in the same directory.

## Integration points
Connects Kconfig's `snd-bcd2000` module promise to the actual source file.

## Risks
Simple file, but a module-name mismatch would break expected module loading or documentation.

## Test/build signals
Build signal is successful `snd-bcd2000.ko` or built-in object generation.
