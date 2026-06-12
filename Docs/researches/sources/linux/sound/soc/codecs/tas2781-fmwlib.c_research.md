# Research: sources/linux/sound/soc/codecs/tas2781-fmwlib.c

## Purpose

`tas2781-fmwlib.c` implements firmware, tuning, RCA configuration, and calibration support for TAS2781-family devices. It parses multiple firmware binary formats, maps block types to device channels, loads register command blocks with retry/checksum handling, selects program/configuration profiles, applies calibration data, and exposes firmware-control entry points to codec drivers.

## Important APIs and Data Structures

- Local helper structs include `struct tas_crc`, `struct blktyp_devidx_map`, and `struct tas2781_cali_specific`.
- Mapping tables translate PPC3 and non-PPC3 block types into device indices and block categories.
- Exported APIs include `tasdevice_rca_parser()`, `tasdevice_select_cfg_blk()`, `tas2781_load_calibration()`, `tasdevice_dsp_parser()`, `tasdevice_calbin_remove()`, `tasdevice_config_info_remove()`, `tasdevice_select_tuningprm_cfg()`, `tasdevice_prmg_load()`, and `tasdevice_tuning_switch()`.
- Parser functions handle fixed headers, variable headers, programs, configurations, TAS5825 variants, calibration bins, function-parameter addresses, and kernel/Git-era block formats.
- Loader functions process single writes, burst writes, delays, field writes, legacy command streams, programmable checksum blocks, and YRAM checksum bookkeeping.

## Control Flow

DSP parsing starts with `tasdevice_dsp_parser()`, which requests `coef_binaryname`, then `tasdevice_dspfw_ready()` validates the magic/header, selects parser/load callbacks based on driver and PPC versions, parses variable header, programs, configurations, and optional function-parameter address metadata. RCA parsing builds configuration info and block data used for pre-power and pre-shutdown block selection.

Block loading works through either kernel-format subblocks or legacy command arrays. `tasdevice_process_block()` decodes command type, selects target channels from device index, and issues register writes, bulk writes, delays, or update_bits calls. Legacy `tasdev_load_blk()` handles single writes, sleep commands, multi-byte writes, retry counts, programmable checksum verification, and YRAM checksum state. Higher-level selection marks active devices as loading, loads required program/config data, updates current program/config fields, and applies calibrated data after configuration loads.

Calibration loading requests a calibration firmware file, parses header/program/config/calibration sections, converts calibration blocks into per-device data arrays, and for TAS2781 may adjust SineGainI when calibrated impedance is below the default. `tasdevice_tuning_switch()` chooses pre-power-up or pre-shutdown RCA blocks and reloads tuning program/config state when appropriate.

## Dependencies

The file depends on firmware loading, I2C headers, regmap, interrupts/OF headers, unaligned big-endian access helpers, CRC/checksum helpers, ASoC headers, TLV headers, and `sound/tas2781.h`. It calls common library callbacks through `struct tasdevice_priv`, including register read/write/bulk write/update_bits and block-load function pointers.

## Integration Points

Codec drivers integrate by setting firmware file names, initializing `tasdevice_priv`, invoking RCA/DSP parsers, selecting tuning profiles/configurations, loading calibration files, and calling tuning switch hooks during power transitions. Exported symbols are namespaced under `SND_SOC_TAS2781_FMWLIB` for firmware-library users.

## Risks

This file parses complex binary formats with many explicit offset and size checks; any missing boundary check can corrupt parser state. Version-dependent callback selection is central and must match firmware generator output. Multi-device loading relies on `is_loading`, `cur_prog`, `cur_conf`, and active-device masks being coherent. Checksum handling includes retry paths and currently logs YRAM checksum data without enforcing it in one path. Calibration conversion assumes exact command counts and layouts.

## Test and Build Signals

Build signals include successful compilation and namespace exports with firmware, regmap, unaligned access, and TAS2781 headers. Runtime signals include valid firmware headers parsing, unsupported versions rejected, RCA blocks applying to intended channels, program/config transitions updating current state, checksum retries behaving predictably, calibration files loading and applying per device, and tuning switch selecting pre-power/pre-shutdown blocks without regmap errors.
