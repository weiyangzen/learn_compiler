# Research: sources/linux/sound/usb/implicit.c

## Purpose
`implicit.c` detects and assigns implicit feedback sync endpoints for USB-audio playback/capture formats, including generic UAC2 descriptors and device-specific quirks.

## Important APIs/data structures
Public functions are `snd_usb_parse_implicit_fb_quirk()` and `snd_usb_find_implicit_fb_sync_format()`. `struct snd_usb_implicit_fb_match` records USB ID, optional interface class, endpoint, interface, and match type. Quirk tables cover fixed, generic, both-direction, and skip cases.

## Control flow
During format parsing, `snd_usb_parse_implicit_fb_quirk()` dispatches by endpoint direction. Playback checks explicit quirks, generic UAC2 implicit feedback usage, Roland/BOSS vendor-class patterns, Pioneer shared-altsetting cases, and optional generic search beside the data interface. Capture handles fixed capture quirks and full-duplex Roland/Pioneer cases. Matching writes sync endpoint/interface/altsetting fields into `audioformat`. Later, `snd_usb_find_implicit_fb_sync_format()` locates the substream and chooses the best format matching rate, channels, and PCM format.

## Dependencies
It depends on USB descriptors, `card.h`, `helper.h`, `pcm.h`, ALSA hw_params helpers, and quirk flags such as playback-first and generic implicit feedback.

## Integration points
Endpoint setup consumes `audioformat` sync fields to open and link endpoints. PCM hw_params uses `snd_usb_find_implicit_fb_sync_format()` to select a compatible sync-side format.

## Risks
Incorrect matching can route playback timing to the wrong capture endpoint or require unavailable full-duplex streams. Vendor-class heuristics are fragile. Fixed-rate reporting via `snd_usb_pcm_has_fixed_rate(subs)` must tolerate missing substreams.

## Test/build signals
Runtime debug logs show added implicit feedback endpoints. Functional signals include successful async playback startup, no zero-byte implicit OUT packets, and no "Cannot find EP" errors for sync endpoints.
