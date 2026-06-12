# Research: sources/linux/include/sound/tas2781-comlib-i2c.h

## Purpose
Declares shared I2C/common-library helper APIs for TAS smart-amplifier device allocation, initialization, reset, register update, and volume controls.

## Important APIs/Data Structures
- Structures: `module`, `tasdevice_priv`, `snd_ctl_elem_value`.
- Functions/helpers: `tasdevice_reset`, `tascodec_init`, `tasdevice_init`, `tasdev_chn_switch`, `tasdevice_dev_update_bits`, `tasdevice_amp_putvol`, `tasdevice_amp_getvol`, `tasdevice_digital_getvol`, `tasdevice_digital_putvol`.
- Key macros/constants include `__TAS2781_COMLIB_I2C_H__`.

## Control Flow
Runtime flow is split between codec probe, register I/O, firmware parsing, calibration loading, and mixer control callbacks. This header provides the shared types and function declarations used across those phases; implementations live outside this file.

## Dependencies
No direct `#include` dependencies are declared; the header relies on includers or primitive C definitions where applicable.

## Integration Points
Integrates TAS codec drivers, common I2C helpers, DSP firmware parsers, calibration loaders, regmap/register access, and ALSA control callbacks.

## Risks
Register-address macros and firmware metadata layouts are device ABI; mistakes can corrupt amplifier configuration, calibration, or multi-device synchronization.

## Test/Build Signals
Build coverage is the TAS codec/common-library/DSP parser code. Runtime signals include successful I2C probe, firmware/calibration parse, register read/write success, and mixer controls changing amplifier state correctly.
