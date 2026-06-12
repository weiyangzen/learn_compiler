# Research: sources/linux/sound/soc/sdw_utils/soc_sdw_rt_amp_coeff_tables.h

## Purpose
This header stores Realtek amplifier BQ coefficient byte tables used by `soc_sdw_rt_amp.c` for platform-specific tuning.

## Important APIs/Data Structures
- Include guard `SND_SOC_SDW_RT_SDW_AMP_COEFF_H`.
- `RT1308_MAX_BQ_REG` and `RT1316_MAX_BQ_REG` define maximum coefficient-buffer sizes.
- `dell_0a5d_bq_params[]` and `dell_0b00_bq_params[]` are `static const u8 __maybe_unused` byte arrays.
- The byte arrays encode register-address/data triples as raw firmware-node payload data.

## Control Flow
The header has no executable control flow. It provides compile-time data included by `soc_sdw_rt_amp.c`. That file selects one table through DMI platform data and publishes it via a software-node property.

## Dependencies
The header assumes `u8` and `__maybe_unused` are already available through including C-file headers. Its direct consumer in the listed files is `soc_sdw_rt_amp.c`.

## Integration Points
`dell_0a5d_bq_params` and `dell_0b00_bq_params` populate `rt_amp_platform_data` instances. The maximum-size constants feed `RT_AMP_MAX_BQ_REG`, giving the consumer a local buffer large enough for both tables.

## Risks
The raw byte arrays are opaque and easy to corrupt without immediate compiler errors. Table size must not exceed `RT_AMP_MAX_BQ_REG`; otherwise the consumer stack copy would overflow. Since the symbols are `static`, every including translation unit would get private copies, but currently only one listed C file includes it.

## Test/Build Signals
Build validates syntax and type availability. Runtime validation is indirect: DMI-matched systems should receive the expected `realtek,bq-params-cnt` and coefficient payload through the Realtek amp software node.
