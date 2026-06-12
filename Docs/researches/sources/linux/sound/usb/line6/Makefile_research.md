# Research: sources/linux/sound/usb/line6/Makefile

## Purpose
The Line 6 Makefile defines object composition for the shared Line 6 USB driver and its device-family modules.

## Important APIs/data structures
`snd-usb-line6-y` is composed from `capture.o`, `driver.o`, `midi.o`, `midibuf.o`, `pcm.o`, and `playback.o`. Family modules are `snd-usb-pod.o`, `snd-usb-podhd.o`, `snd-usb-toneport.o`, and `snd-usb-variax.o`.

## Control flow
There is no runtime flow. Kbuild links common objects into `snd-usb-line6.o` when `CONFIG_SND_USB_LINE6` is enabled and links family modules according to their config symbols.

## Dependencies
It depends on the Kbuild system and Kconfig symbols declared in the same directory.

## Integration points
The common module supplies exported functions used by family-specific modules. The included but unlisted `playback.o` is required by capture/PCM interactions in this subset.

## Risks
Removing an object from `snd-usb-line6-y` can break exported symbols or callbacks expected by device-family modules. Adding code in a new file requires updating this list.

## Test/build signals
Build/link output is the primary signal. Undefined symbols involving `line6_init_pcm`, `line6_init_midi`, capture/playback ops, or core probe helpers indicate composition issues.
