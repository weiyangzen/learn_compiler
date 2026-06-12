# Research: sources/linux/sound/soc/codecs/aw88395/aw88395_device.h

## Purpose

`aw88395_device.h` declares the shared AW88395-family runtime structures and low-level device APIs. It is used by the AW88395 wrapper/device implementation and by AW88399, which reuses the common profile container, calibration, volume, and DSP access types.

## Important APIs/data structures

- Constants define DSP write chunk size, DSP status retry counts, calibration ranges, firmware filename, memory clock/update flags, default channel, delay values, and DSP/show resistance conversion macros.
- Enums define power state, firmware status, memory clock source, DSP work/bypass state, DSP data width, receiver mode, calibration result, and update/force flags.
- `struct aw_volume_desc`, `struct aw_dsp_mem_desc`, `struct aw_cali_desc`, `struct aw_cali_delay_desc`, `struct aw_vmax_desc`, and related calibration backup/config structures store runtime hardware state.
- `struct aw_container` wraps flexible firmware bytes.
- `struct aw_device` is the central shared state for I2C/regmap/device pointers, profile indices, DSP state, channel, firmware/config lengths, fade settings, profile info, CRC config copy, volume, calibration, and voltage limit descriptors.
- Function prototypes expose initialization, firmware/profile loading, power start/stop, volume/mute, profile lookup, ACF validation/config loading, and generic DSP read/write.

## Control flow

The wrapper creates an `aw_device` with `aw88395_init()`, validates/parses firmware with `aw88395_dev_load_acf_check()` and `aw88395_dev_cfg_load()`, calls `aw88395_dev_init()` for initial profile programming, and later calls `aw88395_dev_start()`/`aw88395_dev_stop()` from DAPM. DSP helpers serialize address/data transactions through `dsp_lock`.

## Dependencies

This header includes `aw88395.h`, `aw88395_data_type.h`, and `aw88395_lib.h`. It depends on Linux I2C, regmap, mutex, device, and flexible-array allocation conventions through included headers and implementation users.

## Integration points

`struct aw_device` is the integration object shared by ASoC controls, firmware parsers, DSP access helpers, and AW88399-specific code. Exported APIs are used by `aw88395.c`; the generic DSP read/write and profile structures are also used by `aw88399.c`.

## Risks

Because this is a shared header for more than one chip, constants named `AW88395_*` can still influence AW88399 code that reuses `struct aw_device`; callers must avoid mixing chip-specific register constants with shared data structures. The flexible `aw_container` requires correct allocation via `sizeof`/`struct_size`; undersized allocation would corrupt adjacent memory. Calibration and profile fields are not self-synchronizing except where callers use outer locks or `dsp_lock`.

## Test/build signals

Build signals include clean compilation of AW88395 and AW88399 users against the same declarations. Runtime signals include valid profile counts/names, serialized DSP access under concurrent control paths, calibration values constrained to expected ranges, and correct behavior when firmware status is failed versus OK.
