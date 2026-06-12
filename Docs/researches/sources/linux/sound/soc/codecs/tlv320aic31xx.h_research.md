# Research: sources/linux/sound/soc/codecs/tlv320aic31xx.h

## Purpose
This header defines the TLV320AIC31xx/TLV320DAC31xx codec family constants shared with `tlv320aic31xx.c`: supported rates/formats, codec variant flags, platform data, register addresses, and bit masks.

## Important APIs/Data Structures
- `AIC31XX_RATES` and `AIC31XX_FORMATS` define the DAI capabilities used by the C file.
- Variant flags `AIC31XX_STEREO_CLASS_D_BIT`, `AIC31XX_MINIDSP_BIT`, and `DAC31XX_BIT` compose `enum aic31xx_type`.
- `struct aic31xx_pdata` allows platform data to override codec type, reset GPIO, and MICBIAS voltage.
- `AIC31XX_REG(page, reg)` maps paged register addresses into regmap's flat address space.
- Register macros cover page 0 clocking, interfaces, flags, interrupts, GPIO, DAC/ADC controls, and page 1 analog output, speaker, MICBIAS, and MIC PGA controls.
- Bit masks define PLL/codec clock sources, divider power bits, DAI format/word length/master mode, BCLK inversion/source, DAC mute, power-status flags, interrupt flags, GPIO1 functions, headset detection, headphone common-mode voltage, and MICBIAS fields.

## Control Flow
The header has no runtime flow. The implementation uses these constants to configure regmap defaults/access policy, DAI clocking, DAPM power polling, jack detection, regulator-dependent OCMV setup, and variant-specific controls.

## Dependencies
The header assumes ALSA PCM rate/format macros, jack constants, and kernel `BIT()`/`GENMASK()` macros are available from including files. It also defines a platform data structure used by non-DT board integration.

## Integration Points
`tlv320aic31xx.c` relies on this header for all symbolic register access and variant identification. Machine or platform data code may use `enum aic31xx_type` and `struct aic31xx_pdata`. Jack reporting uses `AIC31XX_JACK_MASK`.

## Risks
- Register paging is encoded by `AIC31XX_REG(page, reg)` and must stay aligned with the C file's regmap range configuration.
- Variant flags are bitfields; tests for DAC-only, stereo class-D, and miniDSP behavior depend on non-overlapping flag values.
- Incorrect status masks would break DAPM power polling and can cause power-up/down timeouts.
- GPIO/headset interrupt masks are shared between configuration and IRQ reporting paths.

## Test/Build Signals
The header is validated by building `tlv320aic31xx.c`. Runtime validation should confirm register writes and reads for PLL setup, DAI format, DAC mute, DAPM power-status polling, headset detection, GPIO1 interrupt routing, MICBIAS, and output common-mode voltage fields.
