# Research: sources/linux/include/sound/tas2781-dsp.h

## Purpose
Defines TAS smart-amplifier DSP firmware, program, configuration, calibration, RCA, and block metadata plus parser/load helper declarations.

## Important APIs/Data Structures
- Structures: `tasdevice_fw_fixed_hdr`, `tasdevice_dspfw_hdr`, `tasdev_blk`, `tasdevice_data`, `tasdevice_prog`, `tasdevice_config`, `tasdevice_calibration`, `fct_param_address`, `tasdevice_fw`, `device`, `tasdevice_rca_hdr`, `tasdev_blk_data`, and 2 more.
- Enums: `tasdevice_dsp_dev_idx`, `tasdevice_fw_state`, `tasdevice_bin_blk_type`.
- Functions/helpers: `tasdevice_select_cfg_blk`, `tasdevice_config_info_remove`, `tasdevice_dsp_remove`, `tasdevice_dsp_parser`, `tasdevice_rca_parser`, `tasdevice_calbin_remove`, `tasdevice_select_tuningprm_cfg`, `tasdevice_prmg_load`, `tasdevice_tuning_switch`, `tas2781_load_calibration`.
- Key macros/constants include `__TAS2781_DSP_H__`, `MAIN_ALL_DEVICES`, `MAIN_DEVICE_A`, `MAIN_DEVICE_B`, `MAIN_DEVICE_C`, `MAIN_DEVICE_D`, `COEFF_DEVICE_A`, `COEFF_DEVICE_B`, `COEFF_DEVICE_C`, `COEFF_DEVICE_D`, `PRE_DEVICE_A`, `PRE_DEVICE_B`, `PRE_DEVICE_C`, `PRE_DEVICE_D`, and 8 more.

## Control Flow
Runtime flow is split between codec probe, register I/O, firmware parsing, calibration loading, and mixer control callbacks. This header provides the shared types and function declarations used across those phases; implementations live outside this file.

## Dependencies
No direct `#include` dependencies are declared; the header relies on includers or primitive C definitions where applicable.

## Integration Points
Integrates TAS codec drivers, common I2C helpers, DSP firmware parsers, calibration loaders, regmap/register access, and ALSA control callbacks.

## Risks
Register-address macros and firmware metadata layouts are device ABI; mistakes can corrupt amplifier configuration, calibration, or multi-device synchronization. Many cross-referenced structures make partial updates risky unless all constructors/parsers are updated together.

## Test/Build Signals
Build coverage is the TAS codec/common-library/DSP parser code. Runtime signals include successful I2C probe, firmware/calibration parse, register read/write success, and mixer controls changing amplifier state correctly.
