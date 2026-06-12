# Research: sources/linux/sound/soc/codecs/aw88395/aw88395_device.c

## Purpose

`aw88395_device.c` implements the low-level AW88395 amplifier runtime: chip detection, DSP register access, profile application, register/DSP firmware updates, calibration setup, power sequencing, mute/fade handling, PLL/status checks, and exported control helpers used by the ASoC wrapper.

## Important APIs/data structures

- Exported entry points include `aw88395_init()`, `aw88395_dev_init()`, `aw88395_dev_start()`, `aw88395_dev_stop()`, `aw88395_dev_fw_update()`, `aw88395_dev_set_volume()`, profile get/set helpers, `aw88395_dev_mute()`, `aw_dev_dsp_write()`, and `aw_dev_dsp_read()`.
- DSP I/O helpers write/read 16-bit or 32-bit DSP data through `AW88395_DSPMADD_REG` and `AW88395_DSPMDAT_REG` under `aw_dev->dsp_lock`.
- Volume and fade state lives in `struct aw_volume_desc`; calibration state lives in `struct aw_cali_desc`; parsed profile data lives in `struct aw_prof_info`.
- Runtime status fields include `status`, `fw_status`, `prof_cur`, `prof_index`, `dsp_cfg`, `dsp_crc_st`, `dsp_fw_len`, and `dsp_cfg_len`.
- Register/DSP address constants come from `aw88395_reg.h`, especially DSP firmware/config bases and calibration/CRC addresses.

## Control flow

Initialization allocates and populates `struct aw_device`, reads `AW88395_CHIP_ID_REG`, validates `AW88395_CHIP_ID`, parses the optional `awinic,audio-channel` property, and initializes defaults. `aw88395_dev_init()` loads parsed ACF profile data, sets default profile/fade values, performs an initial forced firmware update, then leaves the amplifier muted, TX disabled, DSP disabled, amp powered down, and device powered down.

`aw88395_dev_fw_update()` applies the selected profile. It writes register data, mutes, disables DSP if active, switches DSP memory clock to OSC, optionally checks SRAM and writes DSP firmware, writes DSP config, caches a byte-swapped copy for CRC, updates VCALB/RA/F0 delay/VMAX data, switches memory clock back to PLL, and updates `prof_cur`.

`aw88395_dev_start()` powers up, verifies PLL/I2S status, enables the amplifier, checks system status, validates DSP firmware, applies calibration resistance, sets/validates DSP CRC, checks watchdog status, enables I2S feedback TX, unmutes with fade-in, clears interrupts, and marks power on. Failure paths mute/disable DSP, clear interrupts, power down amp and chip, and leave status off.

`aw88395_dev_stop()` mutes with fade-out, disables feedback TX, checks interrupts, disables DSP and amp, optionally reloads DSP firmware/config after interrupt anomalies, then powers down.

## Dependencies

The file depends on Linux regmap, I2C, CRC32C, mutexes, timing sleeps, device tree property reading, and local AW88395 register/data/parser headers. It assumes the wrapper already loaded and validated an ACF container before calling `aw88395_dev_init()`.

## Integration points

ASoC controls call exported profile, volume, mute, start, and stop helpers. `aw88395_lib.c` fills `aw_dev->prof_info`, which this file consumes during firmware updates. `aw88399.c` also uses the exported generic DSP read/write helpers and shared `struct aw_device` definitions. Board firmware and device-tree channel selection determine which profile sections are active.

## Risks

Several paths ignore or defer errors from helper calls; for example `aw_dev_dsp_update_fw()` calls `aw_dev_dsp_update_container()` but returns success regardless of its result in this file. Firmware/config length assumptions affect DSP writes, CRC range calculation, and sample firmware checking. The code casts raw register profile data to `int16_t *`, so odd lengths or endian issues can corrupt register writes. The CRC length check uses `crc_data_len & 0x11`, which is unusual for alignment validation and should be treated carefully. Power sequencing depends on fixed sleeps and retry counts, so marginal clocks or boards can expose timing failures.

## Test/build signals

Build signals include no missing exports between wrapper, AW88399, and parser objects. Runtime signals include correct chip-ID detection, successful ACF parsing, clean initial firmware update, PLL and SYSST checks passing on start, DSP firmware spot-check and CRC passing, watchdog counter nonzero, expected fade/mute behavior, valid profile switches while running, and stop paths recovering after interrupt anomalies without leaving TX or DSP enabled.
