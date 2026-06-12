# Research: sources/linux/sound/usb/midi.h

## Purpose
`midi.h` declares the USB MIDI 1.0 helper API used by USB audio drivers and special device drivers. It also defines the fixed-endpoint quirk data structure used to describe non-standard MIDI endpoints and cable maps.

## Important APIs/Data Structures
- `MIDI_MAX_ENDPOINTS` limits helper-managed endpoint pairs to two per interface.
- `struct snd_usb_midi_endpoint_info` describes fixed endpoint numbers, interrupt intervals, input/output cable bitmasks, and associated jack IDs for up to sixteen cables.
- `__snd_usbmidi_create()` constructs a rawmidi interface with optional explicit USB ID and rawmidi index counter.
- `snd_usbmidi_create()` is the simple wrapper used by callers that do not need to pass a USB ID or shared rawmidi counter.
- Lifecycle helpers stop/start input, disconnect, suspend, and resume all MIDI streams associated with a list entry.
- Comments document which quirk types use this endpoint-info structure or expect `NULL` data.

## Control Flow
Callers pass an ALSA card, USB interface, MIDI instance list, and optional quirk into `snd_usbmidi_create()` or `__snd_usbmidi_create()`. Later, card/device lifecycle code calls the exported stop/start/suspend/resume/disconnect helpers on list entries maintained by the constructor.

## Dependencies
- ALSA card and USB interface types are referenced through function arguments.
- `struct snd_usb_audio_quirk` comes from the USB audio quirk infrastructure.
- Implementation is in `midi.c`, while `midi2.h` can fall back to `__snd_usbmidi_create()` when MIDI 2.0 support is disabled or not applicable.

## Integration Points
The header is included by generic USB audio code, MIDI 2.0 fallback code, and special drivers such as `misc/ua101.c`. The endpoint-info format is the contract for fixed-endpoint quirks and for devices whose descriptors cannot be trusted.

## Risks
- `MIDI_MAX_ENDPOINTS` is a hard architectural limit for this helper; devices needing more endpoint pairs require different handling.
- Incorrect cable masks or jack associations create wrong ALSA port counts or names.
- The wrapper omits rawmidi index sharing, so multi-interface callers should use `__snd_usbmidi_create()` when they need a shared numbering sequence.

## Test/Build Signals
Build signals include successful inclusion by both generic and special USB audio drivers. Runtime signals are indirect: rawmidi devices appear with expected endpoints and lifecycle helpers stop input, resume input, and disconnect without use-after-free after USB removal.
