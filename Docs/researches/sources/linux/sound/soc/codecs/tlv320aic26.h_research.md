# Research: sources/linux/sound/soc/codecs/tlv320aic26.h

## Purpose
This header defines TLV320AIC26 register addresses and enum values used by `tlv320aic26.c`.

## Important APIs/Data Structures
- `AIC26_PAGE_ADDR(page, offset)` encodes page and offset into the 16-bit SPI register address format.
- Register macros cover auxiliary data, auxiliary control/status/reset, audio control, ADC/DAC gain, sidetone, power, filter coefficients, PLL programming, and additional audio control registers.
- `enum aic26_divisors` defines fsref divider values for Audio Control 1.
- `enum aic26_datfm` defines I2S, DSP, right-justified, and left-justified serial formats.
- `enum aic26_wlen` defines 16/20/24/32-bit word-length encodings.

## Control Flow
The header has no executable flow. Its enum values are selected in `aic26_set_fmt()` and `aic26_hw_params()` and are combined into writes to audio control registers.

## Dependencies
The header is self-contained and private to the AIC26 driver. The including C file supplies Linux/SPI/regmap/ASoC dependencies.

## Integration Points
`tlv320aic26.c` uses this file for every register write, including reset, power, PLL, gain, keyclick, and DAI format programming. Any extension for filter coefficient controls would also use the coefficient register macros defined here.

## Risks
- Page-address encoding must match the SPI protocol; incorrect shifts break all register access.
- The header includes many coefficient registers that are not currently exposed, so future code must check the same addressing scheme.
- Enum values are already shifted into register positions; callers must not shift them again.

## Test/Build Signals
Validation is indirect through compiling and exercising `tlv320aic26.c`. Runtime SPI traces should confirm register addresses and values for reset, PLL setup, data format, word length, and gain controls.
