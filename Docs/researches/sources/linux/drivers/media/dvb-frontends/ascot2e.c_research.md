# Research: sources/linux/drivers/media/dvb-frontends/ascot2e.c

## Purpose
This file implements the Sony ASCOT2E terrestrial/cable tuner driver. It attaches tuner operations to an existing DVB frontend and programs tuner registers over I2C for DVB-C, DVB-T, DVB-T2, and related systems.

## Important APIs/data structures
- `enum ascot2e_state` tracks sleep and active states.
- `struct ascot2e_priv` stores the I2C adapter, config, frontend, current frequency, and state.
- `enum ascot2e_tv_system_t` and `struct ascot2e_band_sett` capture system-specific bandwidth and RF settings.
- `ascot2e_attach()` detects the tuner, initializes private state, and installs `dvb_tuner_ops`.
- `ascot2e_set_params()`, `ascot2e_sleep()`, `ascot2e_init()`, and `ascot2e_get_frequency()` implement tuner behavior.

## Control flow
Attach allocates private state, validates the chip over I2C, optionally notifies the parent about tuner selection, and copies tuner ops into the frontend. Set-params chooses a TV-system profile from the frontend delivery system and bandwidth, leaves power save if necessary, computes frequency-dependent register values, writes a multi-register tune sequence, waits for tuning, and caches the requested frequency. Sleep enters power-save mode.

## Dependencies
The file depends on I2C transfers, DVB frontend/tuner APIs, delay helpers, slab allocation, and `ascot2e.h` configuration callbacks. It relies on the parent demodulator/frontend to provide delivery-system and bandwidth properties.

## Integration points
Demodulator drivers call `ascot2e_attach()` to layer tuner ops onto their frontend. The optional `set_tuner_callback` lets a parent with multiple tuners select or route the active tuner before I2C operations.

## Risks
Programming is highly register-sequence dependent, and the driver has limited chip introspection beyond attach detection. Unsupported delivery systems or bandwidths fail at parameter selection. Parent tuner-selection callback failures can prevent attach or tuning depending on call site.

## Test/build signals
Build requires `CONFIG_DVB_ASCOT2E`, DVB core, and I2C. Runtime signals include a successful attach log, correct tuner ID readback, successful tuning across supported bands, and `get_frequency()` returning the cached frequency after set-params.
