# Research: sources/linux/sound/soc/codecs/lpass-macro-common.h

## Purpose
Declares shared LPASS macro flags, version enums, power-domain state, and helper APIs used by Qualcomm LPASS codec macro drivers.

## Important APIs/Data Structures
`LPASS_MACRO_FLAG_HAS_NPL_CLOCK` marks devices that require an `npl` clock, while `LPASS_MACRO_FLAG_RESET_SWR` marks devices needing internal SoundWire reset handling. `enum lpass_version` names LPASS hardware generations. `enum lpass_codec_version` names codec revisions from unknown through v2.9. `struct lpass_macro` stores attached `macro_pd` and `dcodec_pd` power-domain devices. The header declares power-domain init/exit and codec-version setter/getter functions, plus `lpass_macro_pds_exit_action()` for devres cleanup and `lpass_macro_get_codec_version_string()` for logging.

## Control Flow
The header contains only inline helpers. `lpass_macro_pds_exit_action()` forwards a devres callback argument to `lpass_macro_pds_exit()`. `lpass_macro_get_codec_version_string()` maps known enum values through a switch and returns `"NA"` for unsupported or unknown values.

## Dependencies
Requires kernel bit macros for the flag definitions and a visible `struct device` declaration from includers. Its function bodies are implemented in `lpass-macro-common.c`; users must link against that object when using the exported helpers.

## Integration Points
`lpass-rx-macro.c` includes this header for flags, codec-version selection, power-domain initialization, and cleanup. Device match tables can place `LPASS_MACRO_FLAG_*` values in OF match data. Macro drivers can expose human-readable version strings in diagnostics without duplicating enum-to-string logic.

## Risks
The string helper does not include a case for `LPASS_CODEC_VERSION_2_9`, so that version currently reports `"NA"`. Flags are generic but only meaningful if each macro driver explicitly implements the associated behavior. Because the codec version is process-global in the C file, the enum API is not per-device.

## Test/Build Signals
Build signals include successful inclusion by macro drivers and matching declarations with the exported C definitions. Runtime validation is indirect: probe paths should interpret flags correctly, cleanup callbacks should detach power domains, and version-dependent drivers should receive supported enum values before selecting register maps.
