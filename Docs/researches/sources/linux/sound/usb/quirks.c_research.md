# Research: sources/linux/sound/usb/quirks.c

## Purpose
This file implements the USB audio driver's device-specific workaround layer. It turns table quirk declarations into streams, MIDI devices, mixers, boot sequences, interface filtering, sample-format adjustments, endpoint startup behavior, DSD format exposure, control-message delays, and quirk flag initialization.

## Important APIs/Data Structures
The public APIs exported through `quirks.h` include `snd_usb_create_quirk()`, `snd_usb_apply_interface_quirk()`, `snd_usb_apply_boot_quirk()`, `snd_usb_apply_boot_quirk_once()`, `snd_usb_is_big_endian_format()`, `snd_usb_set_format_quirk()`, `snd_usb_select_mode_quirk()`, `snd_usb_endpoint_start_quirk()`, `snd_usb_ctl_msg_quirk()`, `snd_usb_interface_dsd_format_quirks()`, `snd_usb_audioformat_attributes_quirk()`, and the quirk flag helper functions.

The central data structures are `struct snd_usb_audio_quirk`, `struct audioformat`, `struct snd_usb_audio`, `struct snd_usb_substream`, and `struct snd_usb_endpoint`. The file also defines `struct usb_audio_quirk_flags_table` and `struct usb_string_match` for builtin flag matching by VID/PID and optional USB string descriptors.

## Control Flow
`snd_usb_create_quirk()` dispatches by `quirk->type` through a static function table. Composite quirks iterate embedded quirk records and may claim additional interfaces. Standard audio quirks call `snd_usb_parse_audio_interface()`. Fixed endpoint quirks clone a supplied `struct audioformat`, validate interface/altsetting/endpoint indexes, fill missing descriptor-derived fields, add the stream and endpoint records, and initialize pitch/sample rate. MIDI quirks call the MIDI v2 or legacy MIDI creation paths depending on helper choice.

Boot quirk flow is keyed by `USB_ID()` in `snd_usb_apply_boot_quirk()` and `snd_usb_apply_boot_quirk_once()`. Several routines intentionally return `-ENODEV` or `-EAGAIN` after issuing vendor commands or changing USB configuration so the temporary probe is aborted and the device can re-enumerate.

Format and endpoint hooks run later in PCM setup. They set sample rates through vendor messages, adjust stream offsets, select DSD modes, skip unstable initial feedback packets, and apply transfer delays. Quirk flags are initialized first from the builtin table, then optionally adjusted from a module parameter string.

## Dependencies
This file depends on USB core control and interface APIs, ALSA core/PCM/control types, USB Audio Class descriptor definitions, and local modules for card state, mixer creation, MIDI/MIDI2 creation, endpoint registration, PCM operations, clock/sample-rate helpers, stream parsing, and descriptor helper functions.

The quirk flag names must stay aligned with the quirk flag enum in `usbaudio.h`. Fixed stream creation depends on `snd_usb_add_audio_stream()`, `snd_usb_add_endpoint()`, `snd_usb_audioformat_set_sync_ep()`, `snd_usb_init_pitch()`, and `snd_usb_init_sample_rate()`.

## Integration Points
Probe-time integration comes from the USB ID table's `driver_info` payloads and from card setup code that calls boot and interface quirks. Stream integration is direct: successful audio quirks append `audioformat` objects to `snd_usb_audio.pcm_list` and register endpoint objects. MIDI integration uses `snd_usb_midi_v2_create()`, `snd_usbmidi_create()`, and `__snd_usbmidi_create()`.

Runtime integration includes PCM format selection, endpoint start, generic control-message wrapping, mixer behavior through quirk flags, DSD format reporting from `format.c`, and device setup filtering for M-Audio/PreSonus alternate settings.

## Risks
The file encodes many hardware-specific magic values. Incorrect vendor commands can leave a device uninitialized, force unwanted re-enumeration, or set an unsupported clock/rate. Fixed audio formats risk memory ownership mistakes because cloned `audioformat` objects become owned by stream lists after successful registration. Interface skip rules can silently hide valid alternate settings if `device_setup` semantics are wrong.

The builtin flag table returns after the first match, so ordering matters for device-specific exceptions before vendor-wide rules. String matching depends on optional USB manufacturer/product strings and may fail when firmware changes them.

## Test/Build Signals
Build signals include successful compilation against USB/ALSA APIs and enum/name table consistency. Runtime signals include probe messages, ALSA PCM/MIDI device creation, correct endpoint registration, successful boot re-enumeration where expected, stable sample-rate switching, and absence of control transfer failures. Device coverage is hardware-dependent; there are no standalone unit tests in this file.
