# Research: sources/linux/sound/usb/implicit.h

## Purpose
`implicit.h` declares implicit-feedback parsing and sync-format selection APIs for USB-audio stream setup.

## Important APIs/data structures
It declares `snd_usb_parse_implicit_fb_quirk()` and `snd_usb_find_implicit_fb_sync_format()`. The latter returns a `const struct audioformat *` and may report whether the sync side has a fixed rate.

## Control flow
The header has no executable logic. Format parsing calls the quirk parser after endpoint metadata is known. PCM hw_params calls the sync-format finder when a target format needs an implicit feedback source.

## Dependencies
The API references `struct snd_usb_audio`, `struct audioformat`, `struct usb_host_interface`, `struct snd_pcm_hw_params`, and ALSA stream direction constants.

## Integration points
It bridges descriptor parsing to endpoint/PCM configuration. Results feed `snd_usb_endpoint_open()` for sync endpoints and `snd_usb_endpoint_set_sync()`.

## Risks
Callers must pass the correct stream direction for sync-format lookup. A null return requires fallback or failure handling; blindly dereferencing would break devices without matching sync formats.

## Test/build signals
Compile coverage catches signature changes. Runtime coverage comes from devices using implicit feedback and from debug logs produced in `implicit.c`.
