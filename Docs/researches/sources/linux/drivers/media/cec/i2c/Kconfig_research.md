# Research: sources/linux/drivers/media/cec/i2c/Kconfig

## Purpose
This Kconfig file defines I2C-attached CEC controller drivers.

## Important APIs/Data Structures
It provides `CEC_CH7322` for the Chrontel CH7322 controller and `CEC_NXP_TDA9950` for NXP TDA9950/TDA998x CEC support. Both select `CEC_CORE`; CH7322 also selects regmap support, while TDA9950 selects `CEC_NOTIFIER`.

## Control Flow
When the CEC driver menu sources this file, users can select either I2C CEC driver if dependencies are met. Selected symbols feed `drivers/media/cec/i2c/Makefile`.

## Dependencies
Both drivers depend on `I2C`. `CEC_CH7322` selects `REGMAP` and `REGMAP_I2C`; `CEC_NXP_TDA9950` defaults to `DRM_I2C_NXP_TDA998X` and selects notifier support.

## Integration Points
The symbols compile `ch7322.o` and `tda9950.o`, each exposing a CEC adapter through the core framework. TDA9950 integrates with HDMI connector physical-address propagation through the notifier.

## Risks
Missing `CEC_NOTIFIER` for drivers that require connector state would break physical address updates. Incorrect defaults around the TDA998x encoder can surprise builds that expect the embedded CEC block to follow the HDMI encoder configuration.

## Test/Build Signals
Signals include I2C CEC driver entries appearing under the CEC support menu and successful module or built-in builds for CH7322 and TDA9950 with their selected core dependencies.
