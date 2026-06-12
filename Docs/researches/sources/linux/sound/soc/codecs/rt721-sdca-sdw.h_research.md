# Research: sources/linux/sound/soc/codecs/rt721-sdca-sdw.h

## Purpose
This header provides the RT721 SDCA SoundWire regmap default tables. It seeds both the normal 8-bit SDCA register cache and the 16-bit MBQ/vendor register cache used by the RT721 bus wrapper.

## Important APIs/Data Structures
`rt721_sdca_reg_defaults[]` covers SDCA control defaults for jack codec, mic array, HID, and amplifier functions, including sample-frequency indexes, power states, mute bits, and low-level SoundWire-visible registers. `rt721_sdca_mbq_defaults[]` covers vendor/index register defaults and MBQ SDCA volume/gain registers for headphone, headset mic, DMIC, speaker amp, and platform gain controls.

## Control Flow
The header has no executable logic. `rt721-sdca-sdw.c` includes it and installs these arrays in `rt721_sdca_regmap` and `rt721_sdca_mbq_regmap`, so regcache has a defined state before first hardware attach and during suspend.

## Dependencies
It requires regmap and SoundWire register definitions, plus SDCA function/entity/channel macros from `rt721-sdca.h` included before this header in the C file. The default addresses must match the readable-register callbacks in the bus wrapper and the control addresses used by `rt721-sdca.c`.

## Integration Points
The default mutes and power states shape initial ALSA/DAPM behavior for jack codec, mic array, and amp paths. MBQ volume defaults back the get paths for ASoC controls before hardware has been synchronized.

## Risks
Defaults that are not listed as readable/cacheable in the wrapper will not behave as intended. Mute and power defaults directly affect whether audio paths come up silent, so mismatches can produce unexpected playback/capture state. Because SDCA control macros expand to 32-bit addresses, entity or channel macro changes can silently shift default entries.

## Test/Build Signals
Build validates that all referenced SDCA macros are available. Runtime validation should compare initial control values, DAPM power defaults, and post-resume regcache sync against expected hardware state for headphone, headset mic, DMIC, and speaker amp paths.
