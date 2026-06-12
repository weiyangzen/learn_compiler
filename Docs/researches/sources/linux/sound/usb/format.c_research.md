# Research: sources/linux/sound/usb/format.c

## Purpose
`format.c` parses USB Audio Streaming format descriptors into `struct audioformat` capabilities: PCM/DSD format bits, channel counts, frame sizes, and supported sample-rate tables for UAC1, UAC2, and UAC3.

## Important APIs/data structures
Public functions are `snd_usb_parse_audio_format()` and `snd_usb_parse_audio_format_v3()`. Important helpers include `parse_audio_format_i_type()`, `parse_audio_format_rates_v1()`, `parse_audio_format_rates_v2v3()`, `parse_uac2_sample_rate_range()`, `validate_sample_rate_table_v2v3()`, and fixed-rate/min-max helpers.

## Control flow
Parsing dispatches by descriptor format type. Type I/III maps USB format tags and sample widths to ALSA PCM format bits, applies DSD and endian quirks, then gathers rates. UAC1 reads discrete or continuous rates from descriptor bytes. UAC2/UAC3 finds the clock source, requests `UAC2_CS_RANGE`, parses min/max/resolution triplets, optionally filters device-specific invalid rates, validates alternate-setting compatibility for known devices, and computes min/max/rate bitmasks. Type II handles MPEG/AC3-like streams and frame size metadata.

## Dependencies
It depends on `card.h`, `helper.h`, `clock.h`, USB audio descriptor headers, ALSA PCM format/rate helpers, and quirk helpers for endian and DSD handling.

## Integration points
Parsed `audioformat` records are later used by PCM hw constraints, endpoint setup, implicit-feedback matching, and clock/rate initialization.

## Risks
Descriptor data is device-provided and often noncompliant. Risks include malformed lengths, huge rate ranges, zero rates, wrong channel counts, unsafe validation control transfers, and quirks that narrow valid rates for specific hardware.

## Test/build signals
Runtime logs include unsupported format bits, invalid descriptors, unable-to-retrieve sample-rate range, invalid UAC2 rates, and channel/rate filtering messages. Build depends on UAC3 descriptor definitions and ALSA PCM format constants.
