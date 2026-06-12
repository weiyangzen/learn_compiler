# Research: sources/linux/drivers/media/dvb-frontends/cxd2820r_core.c

## Purpose

`cxd2820r_core.c` is the central binding, dispatch, and shared utility layer for the Sony CXD2820R DVB-T/T2/C demodulator. It owns I2C-client probe/remove, regmap creation for the chip's two register banks, frontend ops, GPIO support, I2C gate control, legacy attach wrapping, and delivery-system dispatch to the C/T/T2 mode files.

## Important APIs/data structures

- `cxd2820r_wr_reg_val_mask_tab()` is the shared table-write helper implemented here; other single/bulk register helper prototypes are declared in `cxd2820r_priv.h` but are not defined in this scoped source set.
- `cxd2820r_gpio()` maps three GPIO descriptors into hardware registers `0x0089` and `0x008e`.
- `cxd2820r_ops` is the DVB frontend operation table for `SYS_DVBT`, `SYS_DVBT2`, and `SYS_DVBC_ANNEX_A`.
- `cxd2820r_attach()` is a legacy wrapper that creates an I2C client and returns the probed frontend.
- `cxd2820r_probe()` allocates `struct cxd2820r_priv`, creates regmaps, validates chip ID `0xe1`, registers the second I2C address, optional GPIO chip, and frontend ops.

## Control flow

The frontend ops in this file dispatch by `dtv_property_cache.delivery_system`. `set_frontend` initializes and tunes the selected mode; `read_status`, `get_frontend`, `sleep`, and `get_tune_settings` call the corresponding C/T/T2 helpers. `read_ber`, `read_signal_strength`, and `read_snr` adapt DVBv5 counters to legacy DVBv3 callbacks.

The custom `search` implementation alternates between DVB-T and DVB-T2 when the last tune failed, sets the frontend, waits in 50 ms intervals for a lock count tuned to the delivery system, and returns success, again, or error. Probe sets up regmap range-window configs for the main and secondary I2C clients, validates the hardware, registers GPIOs when requested, and fills platform callback `get_dvb_frontend`.

## Dependencies

The file depends on I2C core, regmap, DVB frontend core, optional GPIOLIB, `cxd2820r.h`, and internal mode functions declared by `cxd2820r_priv.h`. It assumes the hardware exposes two I2C addresses: the configured client and a dummy client at `addr | (1 << 1)`.

## Integration points

Direct I2C-client users provide `struct cxd2820r_platform_data`. Legacy users call `cxd2820r_attach()`, which maps `struct cxd2820r_config` into platform data and instantiates the I2C client. Tuner drivers interact through frontend `tuner_ops`, while board code can use exported GPIO chip bases or static GPIO encoding.

## Risks

- `cxd2820r_attach()` calls `i2c_client_has_driver(client)` without checking for an error pointer from `i2c_new_client_device()`.
- The private header contains a duplicate `cxd2820r_wr_regs()` prototype and several register-helper declarations whose definitions are not present in this scoped source set, hinting at maintenance drift or dead declarations.
- Search fallback mutates `c->delivery_system` between DVB-T and DVB-T2 based on last failure, which can surprise callers expecting a fixed system.
- GPIO behavior differs substantially depending on `CONFIG_GPIOLIB`.
- Release ownership differs between legacy attach and direct I2C binding; wrong platform data can cause lifetime mistakes.

## Test/build signals

Build with and without `CONFIG_GPIOLIB`, and through both direct I2C and legacy attach paths. Runtime signals include chip ID `0xe1`, successful creation of both regmaps, optional GPIO registration, I2C gate toggling, lock acquisition for DVB-T/T2/C, mode switching in search, and clean remove/release without double-freeing the I2C client.
