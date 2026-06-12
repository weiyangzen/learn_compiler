# Research: sources/linux/sound/usb/proc.h

## Purpose
This header declares the USB audio procfs registration helpers implemented in `proc.c`.

## Important APIs/Data Structures
The two declarations are `snd_usb_audio_create_proc(struct snd_usb_audio *chip)` for device-level entries and `snd_usb_proc_pcm_format_add(struct snd_usb_stream *stream)` for per-PCM stream format/status entries.

## Control Flow
There is no executable flow in the header. It defines the interface used by card and stream setup code to publish ALSA proc diagnostics.

## Dependencies
The prototypes reference `struct snd_usb_audio` and `struct snd_usb_stream`, which are USB audio core structures defined outside this header. Callers need the relevant core definitions available.

## Integration Points
USB audio card creation can include this header to add `usbbus` and `usbid` entries, while stream creation can add `streamN` entries. The implementation integrates with ALSA `snd_info` read-only proc nodes.

## Risks
The header itself has little risk; the main integration risk is missing calls from setup paths, which would remove diagnostic visibility without affecting audio streaming.

## Test/Build Signals
Build validation is successful inclusion and linkage against `proc.c`. Runtime validation is visible ALSA proc entries for USB audio devices and streams.
