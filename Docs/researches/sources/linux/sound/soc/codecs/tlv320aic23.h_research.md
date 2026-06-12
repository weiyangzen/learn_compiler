# Research: sources/linux/sound/soc/codecs/tlv320aic23.h

## Purpose
This header defines the shared TLV320AIC23 codec interface for both transport wrappers and the core driver. It declares the exported regmap configuration and probe function, plus register and bitfield constants.

## Important APIs/Data Structures
- `extern const struct regmap_config tlv320aic23_regmap` is used by I2C and SPI wrappers.
- `int tlv320aic23_probe(struct device *dev, struct regmap *regmap)` is the shared registration entry point.
- Register macros cover line input volume, headphone volume, analog path, digital path, power, digital format, sample rate, active, and reset registers.
- Bitfield macros define line input update/mute, headphone zero-cross/defaults, analog path source/bypass/mic boost, DAC mute/de-emphasis, power-down bits, DAI master/format/word-length fields, sample-rate fields, and sidetone encodings.

## Control Flow
The header has no runtime flow. The transport wrappers include it to initialize regmap and invoke the common probe, while the core includes it to program hardware registers and expose controls.

## Dependencies
The declarations forward-declare `struct device` and `struct regmap_config`, keeping the header lightweight. Actual use requires Linux regmap, device, SPI/I2C, and ASoC support in the including C files.

## Integration Points
This file is the contract between `tlv320aic23.c`, `tlv320aic23-i2c.c`, and `tlv320aic23-spi.c`. Any change to the exported probe signature or regmap config declaration affects both transport wrappers.

## Risks
- Register values are 9-bit, so masks must match the core regmap config.
- The header exposes many device encodings that are used directly in bit operations; incorrect constants cause silent hardware misconfiguration.
- Shared declarations mean transport wrappers compile only if the core exports matching symbols.

## Test/Build Signals
Validation comes from compiling the core and both wrappers together. Runtime checks should confirm reset, power, sample-rate, DAI format, and mute bits produce expected bus writes.
