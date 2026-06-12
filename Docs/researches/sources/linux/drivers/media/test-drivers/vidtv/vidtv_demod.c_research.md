# Research: sources/linux/drivers/media/test-drivers/vidtv/vidtv_demod.c

## Purpose

This file implements the vidtv virtual demodulator as an I2C driver exposing DVB frontend operations. It simulates lock state, CNR/signal statistics, tune interaction with the virtual tuner, and DVB-S/S2 control callbacks.

## Important APIs/Data Structures

- CNR threshold tables map DVB-T/T2, DVB-C, DVB-S, and DVB-S2 modulation/FEC pairs to quality thresholds.
- `vidtv_match_cnr_s()` selects the threshold row from the frontend property cache.
- `vidtv_clean_stats()` initializes DVBv5 stat lengths and scales.
- `vidtv_demod_update_stats()` updates strength, CNR, error, and block-count statistic scales/values.
- `vidtv_demod_ops` is the exported `dvb_frontend_ops` table.
- `vidtv_demod_i2c_driver` binds I2C id `"dvb_vidtv_demod"`.

## Control Flow

- I2C probe allocates `vidtv_demod_state`, copies frontend ops, copies platform config, stores the state as client data, and initializes stats.
- `set_frontend` calls tuner `set_params`, reads tuner CNR/status, and sets full frontend lock when CNR is positive.
- `read_status` may randomly drop or recover lock based on configured probabilities and threshold comparisons, then updates stats.
- `read_signal_strength` returns the cached strength stat.
- Release/remove free the demod state.

## Dependencies

- Linux I2C, module, random, ratelimit, allocation, and workqueue-related headers.
- DVB frontend APIs and `vidtv_demod.h`.
- Runtime tuner ops supplied through the frontend by the bridge/tuner modules.

## Integration Points

- `vidtv_bridge.c` creates the virtual demod I2C client, retrieves the embedded frontend, and attaches tuner ops to it.
- Userspace tune/status/stat calls flow through `vidtv_demod_ops`.
- The mux/bridge checks frontend lock before starting stream delivery.

## Risks

- Lock simulation uses randomness and module parameters, so tests must account for nondeterministic lock loss/recovery.
- Unsupported delivery-system or modulation/FEC combinations produce no threshold match and skip low-SNR lock simulation.
- `read_signal_strength` returns the cached stat union field as `uvalue` although strength is updated as signed dB value, so interpretation depends on DVB stat conventions.
- I2C platform data must match `struct vidtv_demod_config`.

## Test/Build Signals

- Build signal is a `dvb-vidtv-demod` module and successful I2C driver registration.
- Runtime signals are successful virtual frontend probe, tune calls invoking tuner ops, `FE_HAS_LOCK` status after valid tuning, and DVBv5 statistics with CNR/strength scales populated.
