# Research: sources/linux/sound/usb/stream.h

## Purpose
This header declares the small public interface for USB audio stream discovery and stream registration. It separates stream parsing/creation from callers such as quirk handlers and card probe code.

## Important APIs/Data Structures
`snd_usb_parse_audio_interface()` parses all relevant alternate settings for a USB interface number and registers discovered streams. `snd_usb_add_audio_stream()` adds a prepared `struct audioformat` to the appropriate ALSA PCM stream and optionally consumes a `struct snd_usb_power_domain` pointer.

The API works with `struct snd_usb_audio`, `struct audioformat`, and `struct snd_usb_power_domain`.

## Control Flow
The header has no executable flow. Its declarations support two paths: descriptor-driven parsing through `snd_usb_parse_audio_interface()` and fixed-format quirk registration through `snd_usb_add_audio_stream()`.

## Dependencies
Callers need the definitions of `struct snd_usb_audio`, `struct audioformat`, and `struct snd_usb_power_domain` from the USB audio subsystem. The implementation depends on ALSA PCM and USB descriptor infrastructure, but this header intentionally keeps the dependency surface minimal.

## Integration Points
`quirks.c` uses both declarations: standard audio quirks call the parser, while fixed endpoint quirks build an `audioformat` and call the adder directly. Probe code can use the parser for ordinary USB Audio Class interfaces.

## Risks
The important contract is ownership: after a successful `snd_usb_add_audio_stream()` call, the supplied `audioformat` is owned by the stream list and must not be freed by the caller. If a power-domain pointer is supplied and consumed, the implementation clears it; callers must handle the unconsumed case.

## Test/Build Signals
Compile success confirms that callers and implementation agree on signatures. Runtime signals are the creation of ALSA PCM devices and correct cleanup of formats/power domains on card teardown.
