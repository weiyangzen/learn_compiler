# Research: sources/linux/drivers/media/dvb-frontends/mxl5xx.c

## Purpose
This file implements the MaxLinear MxL5xx Hydra DVB-S/DVB-S2/DSS tuner-demodulator frontend. It exposes `mxl5xx_attach()` to board drivers, creates one `dvb_frontend` per demod path, shares a common hardware base across frontends on the same I2C adapter/address, loads Hydra firmware when needed, configures transport-stream output, tunes satellite parameters, and reports lock/statistics through DVB frontend callbacks.

## Important APIs/Data Structures
The private state is split between `struct mxl_base`, which owns shared chip state, I2C/status/tune mutexes, firmware version, SKU data, demod/tuner counts, TS maps, and command buffers, and `struct mxl`, which owns per-frontend demod/tuner selection, current tuner use, and `dvb_frontend`. Public integration is `mxl5xx_attach(struct i2c_adapter *, struct mxl5xx_cfg *, u32 demod, u32 tuner, int (**fn_set_input)(...))`. Important helper APIs include register access (`read_register`, `write_register`, `read_register_block`, `update_by_mnemonic`), firmware loading (`firmware_download`, `do_firmware_download`, `write_fw_segment`), command construction via `BUILD_HYDRA_CMD`, and frontend operations in `mxl_ops`.

## Control Flow
Attach allocates per-frontend state, reuses or creates a shared `mxl_base`, probes new hardware, and returns the frontend plus a tuner-input setter. Probe validates SKU, configures crystal, loads firmware if the heartbeat is absent, reads firmware info, configures XPT muxing, serial TS output, and drive strength for each available demod. Tuning validates frequency/symbol rate, translates delivery system to Hydra demod parameters, optionally programs DVB-S2 scrambling, serializes tuning with `tune_lock`, and sends `MXL_HYDRA_DEMOD_SET_PARAM_CMD`. Status reads lock registers under `status_lock`, then updates strength, CNR, and BER counters. Sleep aborts tune and disables a tuner when no frontend still uses it.

## Dependencies
The implementation depends on Linux I2C, mutexes, firmware/vmalloc helpers, DVB frontend APIs, endian helpers, and local Hydra definitions in `mxl5xx.h`, `mxl5xx_defs.h`, and `mxl5xx_regs.h`. It expects firmware data either directly in `mxl5xx_cfg::fw` or through `fw_read`.

## Integration Points
Board drivers call `mxl5xx_attach()`, pass hardware clocks/capacitance/firmware hooks through `struct mxl5xx_cfg`, and may use the returned `set_input` callback to switch tuner routing. The DVB core invokes `init`, `tune`, `read_status`, `get_frontend`, `sleep`, and `release`. The file exports `mxl5xx_attach` with `EXPORT_SYMBOL_GPL`.

## Risks
The driver uses many hard-coded register fields and SKU-specific branches, so regressions can be hardware-specific. Several helper paths return `-1` rather than precise errno values. Firmware parsing and block writes assume valid MBIN layout after lightweight validation. Shared-base lifetime and tuner-use accounting require correct attach/release pairing. DiSEqC master command handling is stubbed out, which may surprise callers expecting full satellite control.

## Test/Build Signals
Build coverage comes from `CONFIG_DVB_MXL5XX` and successful resolution of local Hydra definitions. Runtime signals include SKU validation logs, firmware heartbeat/version logs, successful TS configuration, tune command success, DVB lock bits, and updated `dtv_property_cache` statistics. Hardware validation should exercise multiple demods sharing one base, firmware-load and warm-firmware paths, tuner disable on sleep, and DVB-S/DVB-S2/DSS tuning.
