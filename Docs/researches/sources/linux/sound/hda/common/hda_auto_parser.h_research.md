# Research: sources/linux/sound/hda/common/hda_auto_parser.h

## Purpose
`hda_auto_parser.h` declares the shared data model and helper APIs for automatic parsing of HD-audio BIOS pin default configuration. Codec drivers use it to classify pins into line-out, speaker, headphone, input, digital, and mono roles.

## Important APIs/data structures
- Pin role enums define input types (`AUTO_PIN_MIC`, `AUTO_PIN_LINE_IN`, `AUTO_PIN_CD`, `AUTO_PIN_AUX`) and output groups (`AUTO_PIN_LINE_OUT`, `AUTO_PIN_SPEAKER_OUT`, `AUTO_PIN_HP_OUT`).
- `struct auto_pin_cfg_item` represents one input pin, including headset/headphone mic flags, boost-on-pin, and ordering.
- `struct auto_pin_cfg` is the parser result: line-out pins, speaker pins, headphone pins, input list, digital out/in pins and types, mono out pin, and selected line-out type.
- `snd_hda_parse_pin_defcfg()` is the main parser declaration.
- Label helpers include `hda_get_autocfg_input_label()` and `snd_hda_get_pin_label()`.
- Inline accessors normalize HP and speaker output lists when those are represented as `line_outs`.

## Control flow
The header itself has no implementation. Typical use is: a codec driver calls `snd_hda_parse_pin_defcfg()`, receives an `auto_pin_cfg`, then builds mixer controls, jack controls, and routing based on the categorized pins. The inline helpers hide whether headphone or speaker outputs were parsed as dedicated arrays or as the primary line-out array.

## Dependencies
It includes `hda_local.h` for `struct hda_codec`, `hda_nid_t`, and `HDA_MAX_OUTS`. Parser behavior flags refer to headset/headphone mic handling and output fixups.

## Integration points
- `jack.c` consumes `struct auto_pin_cfg` in `snd_hda_jack_add_kctls()`.
- Codec-specific auto parsers and patch drivers use the structures and labels to build controls and routes.
- Pin default bit helpers from `hda_local.h` are commonly used with this parser output.

## Risks
- Fixed array sizes (`AUTO_CFG_MAX_OUTS`, `AUTO_CFG_MAX_INS`) bound parser output; unusual codecs may exceed the supported model.
- Output role normalization means callers must use `auto_cfg_hp_*()` and `auto_cfg_speaker_*()` helpers when they do not know whether line-out pins were repurposed.
- Headset/headphone mic flags depend on parser condition flags and sequence conventions; incorrect use can produce wrong jack naming or routing.

## Test/build signals
- Build signal is header compatibility with codec parser implementations.
- Runtime signals include correct `/proc/asound/.../codec#*` pin labels, expected jack controls from `jack.c`, and correct auto-configured analog input/output behavior.
