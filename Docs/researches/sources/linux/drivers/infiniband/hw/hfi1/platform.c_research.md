# Research: sources/linux/drivers/infiniband/hw/hfi1/platform.c

## Purpose

This file obtains platform configuration and applies link tuning policy for HFI1 ports. It reads integrated-platform scratch CSR data, discrete-platform EPROM data, or firmware fallback data; derives port and QSFP policy; validates cable power and bitrate; programs QSFP CDR/EQ/amplitude controls; and passes SerDes tuning parameters to the HFI1 8051 firmware.

## Important APIs/Data Structures

- `get_platform_config()` selects the platform config source and fills `dd->platform_config`.
- `free_platform_config()` releases allocated EPROM or firmware fallback config data.
- `get_port_type()` reads the platform port table and records `ppd->port_type`.
- `set_qsfp_tx()` enables or disables all QSFP TX lanes through byte 86.
- `tune_serdes()` is the main public tuning entry point and sets `ppd->driver_link_ready`.
- Static helpers such as `qual_power()`, `qual_bitrate()`, `set_qsfp_high_power()`, `tune_active_qsfp()`, `tune_qsfp()`, and `apply_tunings()` implement policy details.

## Control Flow

- Integrated devices first validate the scratch CSR checksum. If valid, `save_platform_config_fields()` extracts port type, attenuation, TX presets, RX preset, and max QSFP power directly into `ppd`.
- Discrete devices call `eprom_read_platform_config()`. If that fails, both platform types fall back to requesting `hfi1_platform.dat` through the firmware loader.
- `tune_serdes()` initializes link-ready state, skips full tuning for loopback or functional simulation, then branches on `ppd->port_type`.
- Fixed and variable passive paths combine platform and remote attenuation and select passive tuning.
- QSFP paths acquire the QSFP I2C resource, refresh the cache, call `tune_qsfp()` if valid, refresh again after possible writes, then release the resource.
- `tune_qsfp()` classifies cable technology. Passive copper derives total attenuation from platform, cable, and remote values; active cables call `tune_active_qsfp()`.
- `tune_active_qsfp()` disables TX, validates power/bitrate policy, resets stale module state if needed, raises high-power mode, chooses TX/RX preset indexes, applies QSFP CDR/EQ/RX amplitude settings, then re-enables TX.
- `apply_tunings()` writes tuning method, channel loss, external device capabilities, and optional TX EQ settings to 8051 firmware configuration per lane.

## Dependencies

- Platform table enums and bitfield masks from `platform.h`.
- QSFP offsets, cache state, and I2C accessors from `qsfp.h` and `qsfp.c`.
- EPROM and EFI-variable helpers from `eprom.h` and `efivar.h`.
- HFI1 firmware/8051 config helpers such as `read_8051_config()`, `load_8051_config()`, and lane config field IDs.
- Kernel firmware loading and sleep APIs.

## Integration Points

- Link startup calls `tune_serdes()` and checks `ppd->driver_link_ready` before continuing.
- QSFP cache and module-control functions are shared with QSFP/debug/cable-info paths.
- Platform config fields feed port type discovery, link-speed policy, max power policy, attenuation selection, and preset indexes.
- Offline-disabled reasons are reported through `ppd->offline_disabled_reason` for link-management code and diagnostics.

## Risks

- Scratch CSR checksum failure on integrated platforms forces fallback behavior and may leave a port with suboptimal defaults.
- QSFP tuning modifies module memory; `reset_needed` exists to avoid reusing stale settings after repeated tuning passes.
- Cable policy depends on cached EEPROM bytes being fresh and valid. A stale cache can cause wrong power, bitrate, or tuning decisions.
- Many `get_platform_config_field()` calls are best-effort in tuning helpers; missing config fields can silently leave zeroed attenuation or invalid preset values on some paths.
- I2C resource ownership is required while reading/writing QSFP memory; bypassing it risks collisions with other QSFP users.

## Test/Build Signals

- Build signal: this file is sensitive to platform table enum changes, QSFP offset definitions, and firmware config field IDs.
- Config signal: startup should log whether scratch, EPROM, or firmware fallback config was used.
- Link signal: after `tune_serdes()`, `ppd->driver_link_ready` should be set only when tuning policy completed or was intentionally skipped.
- QSFP signal: active cable insertion should refresh cache, possibly set high-power mode, apply CDR/EQ controls, and re-enable TX without I2C errors.
- Policy signal: over-power or too-low-bitrate cables should set the matching offline-disabled reason and leave the link not ready.
