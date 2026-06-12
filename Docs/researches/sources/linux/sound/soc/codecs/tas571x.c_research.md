# Research: sources/linux/sound/soc/codecs/tas571x.c

## Purpose
This file implements a shared I2C ASoC driver for multiple TAS57xx/TAS571x/TAS5733/TAS5753 digital amplifier variants. It abstracts variant-specific supplies, register defaults, volume widths, controls, and regmap configuration while sharing DAI setup, mute handling, coefficient controls, clock-bias handling, DAPM routing, and I2C transfer helpers for variable-width registers.

## Important APIs/Data Structures
`struct tas571x_chip` describes each supported chip variant: supply names, mixer controls, regmap config, and volume register width. `struct tas571x_private` stores the selected chip descriptor, regmap, supplies, optional MCLK, DAI format, reset/PDN GPIOs, and a copied component driver. Custom `tas571x_reg_read()`/`tas571x_reg_write()` handle 1-, 2-, and 4-byte registers, while `tas571x_reg_read_multiword()`/`tas571x_reg_write_multiword()` expose 8- and 20-byte coefficient registers. The `BIQUAD_COEFS` macro creates integer array controls for DSP biquad/mixer coefficients. Per-chip static blocks define controls, defaults, volatility, and `struct tas571x_chip` descriptors.

## Control Flow
`tas571x_i2c_probe()` chooses the chip descriptor from match data, allocates state, requests supplies/GPIOs/clock, initializes regmap, copies and customizes the base component driver, and registers the ASoC component/DAI. DAI format is stored in `tas571x_set_dai_fmt()` and applied in `tas571x_hw_params()` by mapping right-justified/I2S/left-justified plus sample width into the serial data interface register. `tas571x_mute()` toggles shutdown/mute state through `TAS571X_SYS_CTRL_2_REG`. Bias transitions enable or disable the optional master clock when entering or leaving standby/off. Coefficient get/put controls perform direct multiword I2C transfers instead of ordinary regmap scalar operations.

## Dependencies
The driver depends on Linux I2C, regmap, regulators, optional MCLK via the common clock framework, optional reset and power-down GPIOs, OF/I2C match data, ALSA SoC/PCM/TLV APIs, unaligned big-endian helpers, and local register definitions from `tas571x.h`.

## Integration Points
The single `"tas571x-hifi"` DAI is shared by all variants. OF compatible strings and I2C IDs select descriptors for TAS5707, TAS5711, TAS5717, TAS5719, TAS5721, TAS5733, and TAS5753. User space sees variant-specific volume, speaker switch, slew-rate, mixer, and biquad controls. DAPM exposes generic DAC-to-speaker routing, while the variant regmap defaults establish input/PWM muxing and DSP coefficient initial state.

## Risks
Variant descriptors must match actual register widths; using the wrong `vol_reg_size` corrupts volume transfers. Multiword coefficient controls allow full 32-bit values even though hardware effective coefficients are narrower, so user-space tooling must supply valid DSP coefficients. DAI setup only stores format at `set_fmt` time and rejects unsupported formats later during `hw_params`. Optional clock/GPIO/regulator handling is board-sensitive. Regmap access tables must remain synchronized with chip-specific volatile coefficient ranges.

## Test/Build Signals
Build should cover I2C, OF, regmap, regulators, clocks, GPIO, and ASoC. Runtime signals include correct match-data selection, successful regulator enable, optional reset/PDN sequencing, regmap cache initialization, variant controls appearing, coefficient read/write returning full arrays, and DAI format programming for supported widths. Negative tests should cover unsupported formats, invalid match data, failed regulators/GPIOs, wrong chip descriptors, and coefficient transfer short writes or reads.
