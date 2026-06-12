# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv04/i2c/sil164_drv.c

## Purpose
This file implements the Silicon Image SIL164 TMDS transmitter as a nouveau I2C encoder driver. It probes the chip, configures single-link or dual-link TMDS transmission, handles DPMS and hotplug detection, and exposes encoder callbacks to the generic nouveau I2C encoder layer.

## Important APIs/Data Structures
- `struct sil164_priv` holds platform configuration, optional dual-link slave client, and saved register snapshots.
- `sil164_write()` and `sil164_read()` are raw I2C subaddress accessors.
- `sil164_init_state()` programs sync polarity, input width/edge/skew, filter settings, PLL zone, and dual-link state.
- `sil164_encoder_funcs` implements `set_config`, `destroy`, `dpms`, `save`, `restore`, `mode_valid`, `mode_set`, `detect`, `get_modes`, `create_resources`, and `set_property`.
- `sil164_driver` is a `nouveau_i2c_encoder_driver` wrapping the Linux I2C driver plus `encoder_init`.

## Control Flow
The I2C core calls `sil164_probe()`, which validates vendor/device IDs. Nouveau then calls `sil164_encoder_init()` through the generic wrapper, allocating private state and probing address `0x39` for a dual-link slave. During mode set, `sil164_encoder_mode_set()` initializes master and optional slave state and then powers the transmitter on. DPMS toggles the master and only powers the slave for clocks above 165 MHz.

## Dependencies
The driver depends on Linux module/I2C APIs, DRM helper types, nouveau's I2C encoder infrastructure, and the public `sil164_encoder_params` configuration. Register programming uses class-local constants defined in this file.

## Integration Points
It is loaded by `nouveau_i2c_encoder_init()` when board info type `sil164` is requested. The helper callbacks can be installed into DRM encoder helper paths for mode validation, detection, and save/restore. Dual-link support integrates by creating a second I2C client on the same adapter.

## Risks
`sil164_detect_slave()` treats any successful zero-length transfer to `0x39` as a slave and only skips assignment on `IS_ERR`, so a returned client with no functional driver would be risky if I2C core behavior changes. Mode validation has fixed clock thresholds. I2C errors are logged but not propagated in register reads/writes, so bad hardware can leave partially programmed state.

## Test/Build Signals
Build signals include successful module registration with `MODULE_DEVICE_TABLE(i2c, sil164_ids)`. Runtime signals include probe logs with expected vendor/device IDs, correct hotplug status from `SIL164_DETECT`, mode rejection below 32 MHz and above supported limits, and correct single/dual-link power behavior around 165 MHz.
