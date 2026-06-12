# Research: sources/linux/sound/soc/codecs/rt1318-sdw.h

## Purpose

`rt1318-sdw.h` is the private SDCA and implementation-register header for the RT1318 SoundWire amplifier driver. It defines RT1318-specific protection/calibration registers, SDCA function/entity/control IDs, sample-rate index values, and the driver's private state structure.

## Important APIs and Data Structures

- Implementation register macros cover SAPU mode, TCON, speaker temperature protection, initial reciprocal/R0 registers, R0 compare flags, and initial temperature registers.
- `FUNC_NUM_SMART_AMP` and `RT1318_SDCA_ENT_*` macros identify the SDCA smart-amplifier function and entities for PDE23, XU24, FU21, UDMPU21, CS21, and SAPU.
- Control macros identify sample frequency, requested power state, FU mute/volume, cluster routing, and SAPU protection controls.
- `RT1318_SDCA_RATE_*` constants map PCM rates to SDCA sample-frequency indexes.
- `struct rt1318_sdw_priv` stores component, regmap, SoundWire slave, bus params, and hardware-init flags.

## Control Flow

The header has no executable flow. `rt1318-sdw.c` uses these constants in regmap defaults, readable/volatile tables, blind-write initialization, DAPM power transitions, channel-routing controls, and `hw_params()` sample-frequency writes.

## Dependencies

The header includes Linux regmap, SoundWire, SDW type/register, and ASoC headers because its private state and SDCA address construction depend on those types/macros.

## Integration Points

- The SoundWire driver builds SDCA control addresses with `SDW_SDCA_CTL()` and the entity/control IDs here.
- Speaker protection and R0-related register names align this SDW variant with the I2C RT1318 calibration definitions in `rt1318.h`.
- Sample-rate constants are the translation layer between ALSA PCM rates and SDCA CS21 programming.

## Risks

- Several macros use broad names such as `CH_L`, `CH_R`, and `FUNC_NUM_SMART_AMP`; including multiple similar headers together could conflict.
- Typos in hardware register names or values are not type-checkable and would silently generate wrong regmap accesses.
- The header contains definitions that are not all used by the current C file, suggesting shared hardware knowledge that may become stale.

## Test and Build Signals

- Compilation of `rt1318-sdw.c` validates the constant names and include dependencies.
- Runtime sample-rate tests validate `RT1318_SDCA_RATE_*` values through SDCA CS21 programming.
- DAPM and control tests validate PDE/FU/UDMPU entity IDs.
