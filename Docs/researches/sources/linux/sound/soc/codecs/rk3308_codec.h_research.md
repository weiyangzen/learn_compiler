# Research: sources/linux/sound/soc/codecs/rk3308_codec.h

## Purpose
`rk3308_codec.h` defines the register map and bit fields used by the RK3308 internal codec driver. It turns the codec's grouped ADC/DAC digital and analog register layout into macros consumed by `rk3308_codec.c`.

## Important APIs/Data Structures
The header provides address macros for global control, four ADC digital groups, ALC left/right blocks, DAC digital registers, four ADC analog groups, and DAC analog registers. Offset macros such as `RK3308_ADC_DIG_OFFSET(ch)` and `RK3308_ADC_ANA_OFFSET(ch)` encode the repeating channel-pair layout. It defines bit masks and shifted values for I2S mode, master mode, word/frame length, clock polarity, mono mode, BIST selection, HPF cutoff and disable, data selection, digital gain, analog gain, lineout/headphone mute and gain, HPMIX gain, zero-cross detection, micbias level range, and version-specific RK3308BS DAC fields.

## Control Flow
This file has no runtime control flow. It shapes the driver's control flow by letting loops over ADC groups generate register addresses consistently and by separating version-specific bit names used when `rk3308_codec.c` detects codec revision C.

## Dependencies
The header relies on common kernel bit macros such as `BIT()` and mask conventions supplied by included kernel headers in the C file. It is private to the RK3308 codec implementation and is included directly by `rk3308_codec.c`.

## Integration Points
`rk3308_codec.c` uses these macros for every regmap read, write, and update; for SOC control declarations; for DAPM widgets/routes; and for DAI format and `hw_params` programming. The repeated ADC group macros are central to the driver's support for up to eight capture channels.

## Risks
Because this is a dense register-definition header, typo risk is high: a wrong shift, mask, offset, or version-specific alias can silently program the wrong hardware field. Some comments mark registers as version C only, so callers must continue to guard those writes by detected codec version. Group offset macros mask the group with `0x3`, which protects address calculation but can hide out-of-range group values by wrapping them.

## Test/Build Signals
The header is validated at build time by successful compilation of `rk3308_codec.c` and by the absence of undefined register macros. Runtime validation comes from correct behavior of microphone volume/switch controls, HPF enums, DAI format selection, multi-channel capture group enables, DAC playback, and version-C-only digital gain initialization.
