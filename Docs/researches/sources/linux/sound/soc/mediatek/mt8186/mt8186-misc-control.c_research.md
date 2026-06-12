# Research: sources/linux/sound/soc/mediatek/mt8186/mt8186-misc-control.c

## Purpose
This file adds miscellaneous ALSA controls for the MT8186 AFE sine generator. These controls select loopback/output mode, generated sample rate, amplitude, mute bits, and frequency divisors for internal audio test-signal generation.

## Important APIs/Data Structures
- `mt8186_add_misc_control()` registers the sine-generator controls on a component.
- `mt8186_sgen_mode_str[]`, `mt8186_sgen_rate_str[]`, and `mt8186_sgen_amp_str[]` define user-visible enum labels.
- `mt8186_sgen_mode_idx[]` and `mt8186_sgen_rate_idx[]` translate enum selections to hardware field values.
- Getter/setter callbacks store current state in `struct mt8186_afe_private` fields: `sgen_mode`, `sgen_rate`, and `sgen_amplitude`.

## Control Flow
When the mode control changes, `mt8186_sgen_set()` looks up the hardware mode index. Nonnegative indices program `AFE_SINEGEN_CON2` and enable the DAC bit in `AFE_SINEGEN_CON0`; negative indices disable the generator and set the loopback field to an off value. Rate changes update both channel sine mode fields. Amplitude changes validate against `AMP_DIV_CH1_MASK`, then update both channel amplitude divider fields. Additional `SOC_SINGLE` controls directly expose channel mute and frequency-divider fields.

## Dependencies
The file includes Linux delay, DMA, IO, regmap, and ALSA SoC headers, plus common AFE platform headers and `mt8186-afe-common.h` for register fields and private state.

## Integration Points
This is component-level control code rather than a DAI. The controls interact with the same AFE regmap used by the DAI files and can route sine-generator output into internal loopback modes selected by `AFE_SINEGEN_CON2`.

## Risks
The mode and index arrays must remain exactly aligned; invalid `-1` entries are used as off/unsupported choices. The rate labels include mixed capitalization (`88k`, `96k`, etc.) but map to fixed hardware indices. These controls directly affect shared test-signal hardware and can interfere with normal audio routing if left enabled.

## Test/Build Signals
Build signals include successful compilation of all sine-generator register field macros. Runtime signals are visibility of `Audio_SineGen_*` controls, regmap updates when changing mode/rate/amplitude, and audible or measurable test-tone generation on selected internal paths.
