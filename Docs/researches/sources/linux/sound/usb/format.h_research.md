# Research: sources/linux/sound/usb/format.h

## Purpose
`format.h` declares the USB-audio format parsing entry points used when building stream format lists from descriptors.

## Important APIs/data structures
It exposes `snd_usb_parse_audio_format()` for UAC1/UAC2 format descriptors and `snd_usb_parse_audio_format_v3()` for UAC3 AudioStreaming headers. Both fill a caller-provided `struct audioformat`.

## Control flow
No executable flow exists in the header. The expected caller flow is descriptor discovery, partial `audioformat` setup, call into one of these parsing functions, then insertion into a substream format list if parsing succeeds.

## Dependencies
The declarations reference `struct snd_usb_audio`, `struct audioformat`, `struct uac_format_type_i_continuous_descriptor`, and `struct uac3_as_header_descriptor`.

## Integration points
Stream discovery code consumes this API to populate capabilities later used by ALSA hw constraints, endpoint open compatibility, clock setup, and implicit feedback matching.

## Risks
The UAC3 API accepts an AS header rather than a classic format descriptor, so callers must choose the correct function by protocol. Incorrect prefilled `audioformat` fields such as protocol, iface, altsetting, channels, or clock can poison parsing.

## Test/build signals
Compilation catches descriptor type drift. Runtime validation is visible through accepted/rejected alternate settings and the diagnostic logs emitted by `format.c`.
