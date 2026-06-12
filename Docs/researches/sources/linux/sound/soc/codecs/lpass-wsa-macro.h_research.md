# Research: sources/linux/sound/soc/codecs/lpass-wsa-macro.h

## Purpose
`lpass-wsa-macro.h` provides the small public interface for WSA macro speaker-mode selection. It lets code outside `lpass-wsa-macro.c` request predefined compander and smart-boost settings for a WSA codec component.

## Important APIs/Data Structures
The header defines an anonymous enum with `WSA_MACRO_SPKR_MODE_DEFAULT` and `WSA_MACRO_SPKR_MODE_1`. The comment documents mode 1 as selecting 12 dB compander gain and 5.5 V smartboost maximum.

The only function declaration is:

```c
int wsa_macro_set_spkr_mode(struct snd_soc_component *component, int mode);
```

`lpass-wsa-macro.c` implements this API, stores the selected mode in driver state, and updates WSA compander and boost registers.

## Control Flow
The header has no executable control flow. Its enum value is passed by callers to `wsa_macro_set_spkr_mode()`, which switches on the mode and applies either the mode 1 register profile or the default profile.

## Dependencies
The declaration references `struct snd_soc_component`, so users must include ALSA SoC declarations before or alongside this header. The header uses only include guards and GPL-2.0 SPDX metadata.

## Integration Points
`lpass-wsa-macro.c` includes this header and exports `wsa_macro_set_spkr_mode()` with `EXPORT_SYMBOL()`. Other LPASS codec code or machine drivers can include the header to select WSA speaker mode without knowing the internal WSA register map. The enum values are part of that cross-file contract.

## Risks
The header does not validate mode values; invalid values are handled by the implementation's default branch. Because the enum is anonymous and only two modes are defined, extending speaker profiles requires synchronized updates to this header, the implementation switch, and any machine-driver callers. The function takes a generic `snd_soc_component *`, so callers must ensure it is a WSA macro component before calling.

## Test/Build Signals
Build validation comes from compiling `lpass-wsa-macro.c` and any callers that include this header. Runtime validation is indirect: calling `wsa_macro_set_spkr_mode()` with `WSA_MACRO_SPKR_MODE_1` or default should update the WSA compander and boost register fields and affect subsequent interpolator gain behavior consistently with the selected mode.
