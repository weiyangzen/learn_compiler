# Research: sources/linux/sound/usb/stream.c

## Purpose
This file parses USB Audio Class streaming interfaces and turns valid alternate settings into ALSA PCM streams. It owns `audioformat` lifetime inside `snd_usb_stream` objects, builds channel-map controls, extracts endpoint attributes, supports UAC1/UAC2/UAC3 descriptor differences, and registers data/sync endpoints for later PCM operation.

## Important APIs/Data Structures
The exported APIs are `snd_usb_parse_audio_interface()` and `snd_usb_add_audio_stream()`. Important local helpers include `audio_format_alloc_init()`, `snd_usb_get_audioformat_uac12()`, `snd_usb_get_audioformat_uac3()`, `parse_uac_endpoint_attributes()`, `convert_chmap()`, and `convert_chmap_v3()`.

Core structures include `struct snd_usb_audio`, `struct snd_usb_stream`, `struct snd_usb_substream`, `struct audioformat`, `struct snd_usb_power_domain`, UAC descriptor structs, `struct snd_pcm`, and `struct snd_pcm_chmap_elem`.

## Control Flow
`snd_usb_parse_audio_interface()` parses PCM formats first and repeats for non-PCM formats if any non-Type-I format was discovered. `__snd_usb_parse_audio_interface()` walks all altsettings for an interface, filters invalid/non-isoc endpoints, applies interface quirks, determines stream direction from endpoint address, resolves protocol, then calls a UAC1/2 or UAC3 audioformat parser.

For UAC1/2, descriptor parsing finds AS general and format descriptors, discovers terminal channel/clock data, parses endpoint attributes, applies attribute quirks, parses format/rate details, and builds a channel map. For UAC3, the flow may use BADD profile defaults or fetch high-capability cluster descriptors over control transfers, then parse format and power-domain data.

After an `audioformat` is built, the code filters PCM versus non-PCM passes, sets sync endpoint metadata, adds the format to an existing or new PCM stream, registers data and sync endpoints, and initializes interface/pitch/sample-rate state unless a quirk skips setup.

## Dependencies
The file depends on USB core descriptors and control messaging, ALSA PCM/control/channel-map APIs, and local headers for card state, proc output, quirks, endpoints, PCM ops, descriptor helpers, format parsing, clock/sample-rate initialization, power domains, and media controller cleanup.

`snd_usb_add_audio_stream()` depends on `snd_pcm_new()`, `snd_pcm_new_stream()`, `snd_usb_set_pcm_ops()`, `snd_usb_preallocate_buffer()`, and media/proc helpers. Format parsing depends on `snd_usb_parse_audio_format()` and `snd_usb_parse_audio_format_v3()`.

## Integration Points
Probe and quirk code call `snd_usb_parse_audio_interface()` for standard interfaces and `snd_usb_add_audio_stream()` for fixed-format quirks. The resulting streams populate `chip->pcm_list` and feed PCM open/prepare paths elsewhere. Endpoint registration bridges this parser to transfer scheduling, and channel-map controls expose parsed layout data to user space.

UAC3 power domains integrate with `power.c`; media cleanup integrates with `media.c`; proc reporting integrates with `proc.c`; quirk hooks integrate descriptor parsing with hardware-specific corrections.

## Risks
Descriptor parsing is defensive but still complex. Malformed descriptor lengths, mismatched channel counts, missing terminals, and invalid high-capability cluster sizes can skip formats or return probe errors. Ownership of `audioformat`, `rate_table`, `chmap`, and power-domain pointers is subtle because successful stream addition transfers ownership to stream lists.

Ordering matters when adding formats: matching endpoint/fmt_type appends to an existing substream, empty streams are reused, and new PCM devices are created otherwise. UAC3 control-transfer failures can make otherwise visible interfaces unusable.

## Test/Build Signals
Build signals are successful compilation with ALSA/USB descriptor APIs. Runtime signals include debug messages for added endpoints, ALSA PCM devices appearing with expected playback/capture directions, channel-map controls when channel maps exist, and clean probe behavior for UAC1/UAC2/UAC3 devices. Descriptor failures are visible through device error/warning logs.
