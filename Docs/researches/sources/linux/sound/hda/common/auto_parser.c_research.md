# Research: sources/linux/sound/hda/common/auto_parser.c

## Purpose

`auto_parser.c` is the shared BIOS pin-configuration parser and fixup helper layer for ALSA HD-audio codecs. It converts codec default pin configuration into `struct auto_pin_cfg`, generates stable mixer labels, stores init verbs and pin overrides, applies chained fixups, and chooses model or subsystem-ID quirks.

## Important APIs and Data Structures

- `snd_hda_parse_pin_defcfg()` walks all HDA pin widgets and fills `struct auto_pin_cfg` with line-out, speaker, headphone, analog input, digital output, and digital input pins.
- `struct auto_out_pin` temporarily pairs output pins with sequence values before sorting.
- `struct auto_pin_cfg` and `struct auto_pin_cfg_item` are the central parsed data structures consumed by generic parsers and vendor drivers.
- Label helpers include `snd_hda_get_input_pin_attr()`, `hda_get_autocfg_input_label()`, and `snd_hda_get_pin_label()`.
- Verb and pin helpers include `snd_hda_add_verbs()`, `snd_hda_apply_verbs()`, `snd_hda_apply_pincfgs()`, and the internal `set_pin_targets()`.
- Fixup APIs include `snd_hda_apply_fixup()`, `__snd_hda_apply_fixup()`, `snd_hda_pick_pin_fixup()`, and `snd_hda_pick_fixup()`.
- Fixup tables use `struct hda_fixup`, `struct hda_model_fixup`, `struct hda_quirk`, `struct snd_hda_pin_quirk`, `struct hda_pintbl`, and `struct hda_verb`.

## Control Flow

`snd_hda_parse_pin_defcfg()` clears the target config, iterates codec nodes, filters non-pin or ignored nodes, reads default configuration, validates pin capabilities, and classifies each pin by HDA jack device type. It then applies headset/headphone mic inference, repairs common BIOS layouts where outputs are misclassified, sorts outputs by association and sequence, promotes speaker or headphone pins to primary line-out when needed, reorders channels to ALSA order, sorts inputs, and logs the parsed result.

Label generation derives location and device names from default pin config, then adds prefixes, suffixes, or indices to avoid duplicate mixer names. Verb lists are appended to `codec->verbs` and later replayed at init/resume.

Fixup selection starts with explicit model strings, then alias SSIDs, PCI SSIDs, and codec SSIDs. Application supports pin overrides, verb injection, function callbacks, pin-control targets, and chained fixups with a recursion-depth guard.

## Dependencies

The file depends on HDA codec accessors and macros from `sound/hda_codec.h`, `hda_local.h`, and `hda_auto_parser.h`, plus kernel `sort()` and ALSA array helpers. It calls codec operations such as `snd_hda_codec_get_pincfg()`, `snd_hda_codec_set_pincfg()`, `snd_hda_query_pin_caps()`, `get_wcaps()`, `snd_hda_sequence_write()`, and logging helpers.

## Integration Points

Vendor codec drivers call this file before invoking generic parser setup. In this work item, both `sigmatel.c` and `via.c` rely on `snd_hda_parse_pin_defcfg()`, `snd_hda_add_verbs()`, `snd_hda_pick_fixup()`, and `snd_hda_apply_fixup()`. The generic codec layer consumes `struct auto_pin_cfg` to build mixer controls, PCM paths, jack detection, automute, and power behavior.

## Risks

The parser codifies many BIOS workarounds, so changing classification, sorting, or promotion rules can rename controls, alter channel order, or break speaker/headphone routing. Fixup matching is order-sensitive and can use PCI or codec subsystem IDs; a broad quirk can capture unintended machines. Chained fixups must remain bounded and semantically ordered because pre-probe pin changes affect later auto parsing.

## Test and Build Signals

Build coverage is visible through successful compilation of common HDA and vendor codec drivers. Runtime signals include kernel logs beginning with `autoconfig for ...`, correct mixer labels, expected jack and digital output controls, and fixup log messages such as picked model, PCI SSID, codec SSID, or pin-match fixups. Hardware or codec-parser tests should verify multi-output channel ordering, headset mic inference, and quirk selection.
