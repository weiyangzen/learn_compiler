# Research: sources/linux/sound/soc/codecs/rt1316-sdw.h

## Purpose

`rt1316-sdw.h` is the private SDCA definition header for the RT1316 SoundWire smart-amplifier driver. It names the SDCA function, entity, control, and channel IDs used by `rt1316-sdw.c` and defines the driver's private state container.

## Important APIs and Data Structures

- `FUNC_NUM_SMART_AMP` identifies the RT1316 smart-amplifier SDCA function.
- Entity macros identify PDE23/PDE27/PDE22/PDE24, XU24, FU21, and UDMPU21.
- Control macros identify sample-frequency index, requested power state, bypass, FU mute/volume, and UDMPU cluster controls.
- `CH_L` and `CH_R` are SDCA channel selectors for stereo control addresses.
- `struct rt1316_sdw_priv` stores component, regmap, SoundWire slave, bus params, init flags, and optional BQ parameter buffer/count.

## Control Flow

This header has no executable control flow. Its constants are combined with the SoundWire `SDW_SDCA_CTL()` macro by `rt1316-sdw.c` to form SDCA register addresses for regmap defaults, readable-register filters, controls, DAPM power events, and stream sample-rate programming.

## Dependencies

The header includes regmap, SoundWire core/type/register headers, and ASoC component declarations because the private state embeds those types and the C file builds SDCA addresses.

## Integration Points

- `rt1316_reg_defaults[]`, `rt1316_blind_write[]`, and ALSA controls in `rt1316-sdw.c` all depend on these SDCA IDs.
- DAPM power callbacks write `RT1316_SDCA_CTL_REQ_POWER_STATE` to PDE entities named here.
- Mixer/control code uses `CH_L`/`CH_R` for FU21 mute and stereo SDCA controls.

## Risks

- The generic macro name `FUNC_NUM_SMART_AMP` is not namespaced by chip beyond this header; including multiple Realtek SDCA headers together could conflict.
- Entity/control values are hardware contract values; mistakes compile cleanly but address the wrong SDCA control.
- The private struct has no validation fields for BQ parameter alignment, leaving that risk to the C implementation.

## Test and Build Signals

- Compilation of `rt1316-sdw.c` validates the SDCA constants and type includes.
- Runtime control tests validate that generated SDCA addresses mute/unmute FU21, toggle XU24 bypass, and power the correct PDE entities.
