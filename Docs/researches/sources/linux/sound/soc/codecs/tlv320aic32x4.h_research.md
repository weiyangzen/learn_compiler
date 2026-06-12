# Research: sources/linux/sound/soc/codecs/tlv320aic32x4.h

## Purpose
`tlv320aic32x4.h` is the private shared header for the AIC32x4 codec family. It defines model identifiers, exported helper prototypes, paged register addresses, bit masks, and clock limits used by the bus wrappers, main codec driver, and clock provider.

## Important APIs/Data Structures
- `enum aic32x4_type` distinguishes AIC32X4, AIC32X6, and TAS2505 behavior.
- `extern const struct regmap_config aic32x4_regmap_config` lets bus wrappers reuse the shared register map.
- `aic32x4_probe()`, `aic32x4_remove()`, and `aic32x4_register_clocks()` form the internal module interface.
- `AIC32X4_REG(page, reg)` maps datasheet page/register pairs into regmap addresses.
- Register constants cover page 0 digital controls and page 1 analog/power controls.
- Bit definitions cover PLL, dividers, interface format, DAC/ADC enable, power, mic bias, and clock constraints.

## Control Flow
This header has no runtime control flow. It shapes control flow elsewhere by supplying register encodings for reset, clock setup, DAI format programming, DAPM power bits, regulator-related power configuration, and TAS2505-specific registers.

## Dependencies
- Consumers must include kernel bit helpers such as `BIT()` and `GENMASK()` before using the masks.
- Forward declarations depend on `struct device`, `struct regmap`, and `struct regmap_config`.
- The header is private to the local codec implementation rather than a user-facing UAPI header.

## Integration Points
- I2C/SPI wrappers include it for model IDs, shared regmap config, and probe/remove prototypes.
- `tlv320aic32x4.c` uses nearly all register and mask definitions.
- `tlv320aic32x4-clk.c` uses PLL, divider, mux, and clock limit definitions.

## Risks
- A typo-like macro name `AIC32x4_MICBIAS_MASK` uses lowercase `x`, which can surprise readers and contributors.
- Register values are decimal/page based; incorrect page/register translation would affect all bus backends.
- The exported prototypes are not protected by a higher-level subsystem namespace, so mismatched object selection can surface as link errors.

## Test/Build Signals
- Header health is validated by compiling all AIC32x4 bus, codec, and clock files together.
- Register mask correctness is indirectly tested by successful probe, clock programming, audio routing, and TAS2505 playback.
