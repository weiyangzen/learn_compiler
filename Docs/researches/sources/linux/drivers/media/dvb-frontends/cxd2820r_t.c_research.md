# Research: sources/linux/drivers/media/dvb-frontends/cxd2820r_t.c

## Purpose

`cxd2820r_t.c` implements DVB-T mode for the Sony CXD2820R. It performs DVB-T register setup, bandwidth and IF programming, acquisition start, frontend parameter readback, status decoding, and DVBv5 strength/CNR/BER updates.

## Important APIs/data structures

- `cxd2820r_set_frontend_t()` tunes DVB-T and programs bandwidth-specific timing/filter settings.
- `cxd2820r_get_frontend_t()` reads modulation, transmission mode, guard interval, hierarchy, HP/LP code rates, and inversion.
- `cxd2820r_read_status_t()` maps sync/TS lock to FE status and updates stats.
- `cxd2820r_init_t()`, `cxd2820r_sleep_t()`, and `cxd2820r_get_tune_settings_t()` implement lifecycle and tuning-delay behavior.
- Local bandwidth tables cover 6, 7, and 8 MHz timing and latency parameters.

## Control flow

Tune validates `bandwidth_hz` as 6/7/8 MHz, calls tuner `set_params`, applies the DVB-T setup table if switching from another delivery system, marks `SYS_DVBT`, resets BER-running state, requires tuner `get_if_frequency`, writes the calculated IF value at `0x00b6`, writes bandwidth timing tables at `0x009f`, bandwidth bits at `0x00d7`, latency data at `0x00d9`, then starts acquisition through `0x00ff` and `0x00fe`.

Status reads check demod sync at `0x0010` and TS lock at `0x0073`. A full sync plus TS lock yields `FE_HAS_LOCK`; partial sync yields signal/carrier/viterbi/sync. When signal is present, AGC is inverted and scaled to relative strength. When Viterbi is present, CNR is computed from monitor registers with `intlog10`. When sync exists, the function reads or starts the BER counter and accumulates post-bit errors.

## Dependencies

It depends on `cxd2820r_priv.h`, shared regmap helpers, tuner callbacks, DVB frontend property cache, and math helpers. The code relies on core dispatch and cannot operate without `cxd2820r_core.c`.

## Integration points

`cxd2820r_core.c` calls this file when `delivery_system` is `SYS_DVBT`. Tuner integration is through `fe->ops.tuner_ops.set_params` and `get_if_frequency`. Userspace receives readback parameters and stats through `get_frontend`, `read_status`, and legacy stat adapters in the core file.

## Risks

- Tuning fails for bandwidths other than 6/7/8 MHz.
- Missing `get_if_frequency` returns `-EINVAL`.
- Mode setup is skipped when already in DVB-T; if shared configuration changed externally, a retune may not fully reinitialize the demodulator.
- BER accumulation depends on valid flag bits and explicit restart writes, so polling cadence affects apparent counters.

## Test/build signals

Runtime validation should cover 6, 7, and 8 MHz DVB-T channels, IF-frequency callback behavior, lock state transitions, frontend readback fields, CNR/strength scale changes, and sleep returning the demod to `SYS_UNDEFINED`.
