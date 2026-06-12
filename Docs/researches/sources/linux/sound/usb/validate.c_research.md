# Research: sources/linux/sound/usb/validate.c

## Purpose
This file validates USB Audio Class and USB MIDI class-specific interface descriptors before deeper parsing. It prevents malformed descriptors from causing short reads in parser code while allowing an opt-out through `snd_usb_skip_validation`.

## Important APIs/Data Structures
`struct usb_desc_validator` maps protocol and descriptor subtype to either a fixed minimum size or a custom validation function. Public APIs are `snd_usb_validate_audio_desc()` and `snd_usb_validate_midi_desc()`. Validator tables cover UAC1, UAC2, UAC3, and MIDI streaming descriptors.

## Control Flow
`validate_desc()` ignores non-class-specific interface descriptors, finds a matching validator by subtype and protocol, then either calls the custom function or checks `bLength` against a fixed structure size. Custom validators handle variable-length headers, mixer units, selector units, feature units, processing/extension units, UAC3 power domains, and MIDI out jacks. Public functions dump invalid descriptors and accept them when `snd_usb_skip_validation` is set.

## Dependencies
It depends on Linux USB audio/MIDI descriptor definitions, ALSA USB-audio internals from `usbaudio.h` and `helper.h`, endian helpers, and `print_hex_dump()`.

## Integration Points
USB-audio descriptor parsers call these validators before interpreting class-specific descriptors. The skip-validation module setting provides compatibility for devices with broken descriptors.

## Risks
Validation is intentionally partial for some descriptors because bitmap sizes require later parser context. Unknown descriptor subtypes are accepted. Incorrect minimum-length logic can either reject real devices or allow parser overreads.

## Test/Build Signals
Build signals are availability of UAC1/2/3 and MIDI descriptor structures. Runtime tests should include fuzzed short descriptors, known-buggy devices with skip validation, valid UAC1/2/3 devices, MIDI jack descriptors with variable pins, and parser sanitization paths.
