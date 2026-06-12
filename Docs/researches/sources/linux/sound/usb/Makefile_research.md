# Research: sources/linux/sound/usb/Makefile

## Purpose
Defines ALSA USB sound object composition and subdirectory build selection.

## Important APIs/data structures
Builds `snd-usb-audio-y` from generic USB audio objects such as `card.o`, `clock.o`, `endpoint.o`, `format.o`, `midi.o`, `midi2.o`, `mixer.o`, `pcm.o`, `proc.o`, and others. Adds conditional objects/subdirectories for `misc`, `usx2y`, `caiaq`, `6fire`, `hiface`, `bcd2000`, and QMI/offload support.

## Control flow
Kbuild links generic objects into `snd-usb-audio.o` when `CONFIG_SND_USB_AUDIO` is enabled, adds MIDI 2 object support conditionally, and descends into specialized driver directories according to Kconfig symbols.

## Dependencies
Depends on Kconfig symbols from `sound/usb/Kconfig` and source files in the USB sound tree.

## Integration points
This is the build bridge from `SND_USB_6FIRE`, `SND_USB_CAIAQ`, and `SND_BCD2000` to their subdirectory Makefiles, and from `SND_USB_AUDIO` to `card.c`.

## Risks
Object list drift can cause unresolved symbols or silently omit generic USB audio functionality. Conditional object additions must match Kconfig selections.

## Test/build signals
Build signals are successful creation of `snd-usb-audio.o` and correct descent into `6fire/`, `caiaq/`, and `bcd2000/` when their configs are enabled.
