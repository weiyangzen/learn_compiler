# Research: sources/linux/sound/usb/line6/Kconfig

## Purpose
`Kconfig` defines configuration symbols for the common Line 6 USB support layer and device-family modules.

## Important APIs/data structures
Symbols include `SND_USB_LINE6`, `SND_USB_POD`, `SND_USB_PODHD`, `SND_USB_TONEPORT`, and `SND_USB_VARIAX`. The common symbol selects ALSA raw MIDI, PCM, and hwdep support. TonePort additionally selects LED support.

## Control flow
There is no runtime flow. Configuration flow enables family modules, each selecting the shared Line 6 core.

## Dependencies
It depends on kernel Kconfig and ALSA/LED config symbols.

## Integration points
The Line 6 Makefile uses these symbols to decide which objects to build. Device-specific drivers depend on the common driver, MIDI, PCM, capture, playback, and hwdep support.

## Risks
Missing selects would produce link or feature failures for modules expecting rawmidi, PCM, hwdep, or LEDs. The common symbol is tristate but hidden, so it is enabled through family drivers.

## Test/build signals
Configuration tests should verify each device-family module selects `SND_USB_LINE6` and links. Build failures in rawmidi/PCM/hwdep references indicate missing config dependencies.
