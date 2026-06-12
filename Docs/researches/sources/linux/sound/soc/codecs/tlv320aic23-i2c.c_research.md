# Research: sources/linux/sound/soc/codecs/tlv320aic23-i2c.c

## Purpose
This file is the I2C transport wrapper for the shared TLV320AIC23 ALSA SoC codec driver. It creates an I2C regmap and delegates codec registration to the common `tlv320aic23_probe()` implementation.

## Important APIs/Data Structures
- `tlv320aic23_i2c_probe()` validates I2C adapter support for SMBus byte data, creates a device-managed I2C regmap using `tlv320aic23_regmap`, and calls `tlv320aic23_probe()`.
- `tlv320aic23_id` provides the legacy I2C ID `tlv320aic23`.
- `tlv320aic23_of_match` matches `ti,tlv320aic23` when OF is enabled.
- `tlv320aic23_i2c_driver` binds the probe callback, ID table, and OF match table.

## Control Flow
When the I2C core probes a matching device, the driver checks adapter capability, initializes regmap, and hands the device and regmap to the shared codec core. Registration and all audio behavior are handled in `tlv320aic23.c`.

## Dependencies
This wrapper depends on Linux I2C, regmap, OF, module infrastructure, ASoC headers, and `tlv320aic23.h` for the exported regmap config and shared probe function.

## Integration Points
The file integrates the common AIC23 codec implementation with I2C board descriptions. Device-tree users bind with `ti,tlv320aic23`; board-file/I2C users bind with `tlv320aic23`.

## Risks
- Probe rejects adapters without `I2C_FUNC_SMBUS_BYTE_DATA`, even if another I2C transfer mode might be able to access the part.
- Any regmap initialization error is returned through `tlv320aic23_probe()` because `devm_regmap_init_i2c()` may return an error pointer.
- This file contains no remove path; cleanup relies on device-managed resources and common component registration.

## Test/Build Signals
Compile with I2C, regmap, OF if needed, and ASoC. Runtime validation is successful I2C probe, regmap creation, and subsequent shared codec probe/reset from `tlv320aic23.c`.
