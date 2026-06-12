# Research: sources/linux/drivers/media/tuners/mxl301rf.c

## Purpose
`mxl301rf.c` implements a minimal MaxLinear MxL301RF OFDM tuner I2C driver. The file explicitly notes that it is incomplete: chip initialization/configuration must be performed by the parent device before this driver's init path, and the current implementation mainly wakes the tuner, tunes frequency, enters standby, and reports RF strength.

## Important APIs and Data Structures
- `struct mxl301rf_state` stores a copied `mxl301rf_config` and the `i2c_client`.
- `cfg_to_state()` maps the stored config pointer back to the enclosing state for remove.
- `raw_write()`, `reg_write()`, and `reg_read()` implement I2C access. `reg_read()` writes command prefix `0xfb` plus register before receiving one byte.
- `mxl301rf_get_rf_strength()` triggers RSSI measurement, reads RF input and offset registers, updates `dtv_property_cache.strength`, and returns a percentage-style value through `out`.
- `struct shf` and `shf_tab[]` define spur-shift entries used by `mxl301rf_set_params()`.
- `struct reg_val` tables define packed register/value sequences for tune setup, IDAC setup, and standby.
- `mxl301rf_ops` exposes init, sleep, set_params, and get_rf_strength.

## Control Flow
Probe allocates state, copies platform config from `client->dev.platform_data`, stores the frontend pointer's tuner private data, installs tuner ops, and saves a config pointer as I2C client data. Init only writes register `0x01 = 0x01` to wake the device. Tuning builds two register tables, applies a spur-shift override when the requested frequency is near a table entry, writes the first tune table, converts frequency to a 10.6 fixed-point MHz representation, writes RF frequency/start-tune registers, waits 31 ms, writes a follow-up register, then writes IDAC settings. Sleep writes standby data. Remove recovers state from client data, clears frontend tuner private data, and frees state.

## Dependencies
The file depends on Linux kernel/I2C helpers, delay helpers, DVB frontend types via `mxl301rf.h`, and frontend fields such as `fe->dvb->num`, `fe->id`, `dtv_property_cache.frequency`, and `dtv_property_cache.strength`.

## Integration Points
The module registers as an I2C driver named `mxl301rf`. The parent must provide `struct mxl301rf_config` as platform data with a valid frontend pointer and must perform undisclosed chip initialization/configuration before calling this tuner's init. The tuner ops integrate with standard DVB frontend callbacks.

## Risks
The driver assumes non-NULL platform data and a valid frontend without explicit validation in probe. It also assumes parent firmware/config has initialized the tuner; standalone use will be incomplete. Frequency tuning relies on fixed register tables and PT3-specific assumptions noted in the header comment. RSSI percentage math can underflow/overflow if RF offset exceeds RF input in unexpected ways because unsigned intermediate values are used for `*out`. The packed `struct reg_val` tables are cast to `u8 *`, so layout assumptions are intentional and important.

## Test and Build Signals
Build signals include `module_i2c_driver()` and inclusion of `mxl301rf.h`. Runtime signals include attach info logs and warning logs on tune/init/sleep failure with adapter/frontend identifiers. Tests should cover probe with valid platform data, parent-initialized init wake-up, set_params frequency encoding, spur-shift table hits, sleep table write, RSSI stat scale/value update, remove cleanup, and failure behavior on short I2C transfers.
