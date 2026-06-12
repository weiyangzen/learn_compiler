# Research: sources/linux/sound/hda/codecs/cmedia.c

## Purpose

This file implements a compact generic HDA codec driver for C-Media CMI8888 and CMI9880 codecs. It mostly delegates parsing, control creation, PCM creation, initialization, jack handling, and power management to the generic HDA layer, with one special case for the CMI8888 headphone boost volume.

## Important APIs/Data Structures

- `cmedia_probe()`: allocates `struct hda_gen_spec`, parses pin defaults, invokes generic auto-config parsing, and optionally adds a headphone amp control.
- `cmedia_codec_ops`: maps driver operations to generic HDA helpers.
- `snd_hda_id_cmedia`: codec ID table for `0x13f68888` CMI8888, `0x13f69880` CMI9880, and `0x434d4980` CMI9880.
- CMI8888-specific local mixer template: `HDA_CODEC_VOLUME("Headphone Amp Playback Volume", 0x10, 0, HDA_OUTPUT)`.

## Control Flow

Probe allocates generic spec state, initializes it, and detects whether the matched vendor ID is CMI8888. For CMI8888, NID `0x10` is masked out of normal playback volume selection because it is handled as a separate headphone boost control. After pin parsing and generic auto-config parsing, the driver adds the headphone amp mixer only if pin `0x10` is configured as a headphone output.

All post-probe behavior uses generic operations: generic build controls, build PCMs, init, jack unsolicited event handling, power status checks, stream power management, and remove cleanup.

## Dependencies

- Linux module and slab APIs.
- ALSA HDA core plus local HDA parser, jack, and generic helper headers.
- Generic HDA auto-parser and control helpers.

## Integration Points

- Registered through `module_hda_codec_driver(cmedia_driver)`.
- Integrated into the broader HDA codec bus by the `snd_hda_id_cmedia` table.
- The CMI8888 special control is inserted into the generic control list with `snd_hda_gen_add_kctl()`.

## Risks

- The CMI8888 check compares `id->vendor_id` directly; future ID table changes must preserve that field expectation.
- Masking NID `0x10` from generic volume handling assumes it should only be exposed through the manual headphone amp control.
- The driver has minimal codec-specific fixups, so bad BIOS pin defaults may not be corrected.
- If the CMI8888 pin `0x10` is not configured as `AC_JACK_HP_OUT`, the headphone amp control is not created.

## Test/Build Signals

- Build validates that the small driver links against generic HDA helpers.
- Runtime tests should confirm all three codec IDs bind, generic auto-config produces expected controls/PCMs, and CMI8888 exposes the additional headphone amp volume only when NID `0x10` is a headphone output.
