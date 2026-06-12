# Research: sources/linux/drivers/media/dvb-frontends/cxd2820r_c.c

## Purpose

`cxd2820r_c.c` contains the DVB-C Annex A mode implementation for the Sony CXD2820R demodulator. It programs cable-specific register banks, configures tuner IF frequency, starts acquisition, reports lock and modulation/symbol-rate details, and updates DVBv5 strength/CNR/BER stats.

## Important APIs/data structures

- `cxd2820r_set_frontend_c()` programs tuner params, mode transition registers, IF offset, and acquisition start.
- `cxd2820r_get_frontend_c()` reads symbol rate, QAM modulation, and inversion from the cable monitor bank.
- `cxd2820r_read_status_c()` maps cable sync/TS lock to FE status and updates strength, CNR, and post-bit-error counters.
- `cxd2820r_init_c()`, `cxd2820r_sleep_c()`, and `cxd2820r_get_tune_settings_c()` are the mode lifecycle hooks used by `cxd2820r_core.c`.
- Cable register programming uses `struct reg_val_mask` arrays and shared regmap helpers from `cxd2820r_priv.h`.

## Control flow

On tune, the tuner `set_params` callback is invoked first. If the previous mode is not DVB-C, a cable setup table writes both primary and secondary register banks, including TS mode, TS clock, IF AGC polarity, and cable demod settings. The function marks `priv->delivery_system = SYS_DVBC_ANNEX_A`, stops BER tracking, requires tuner `get_if_frequency`, converts IF against `CXD2820R_CLK`, writes the IF registers at bank-1 `0x0042`, then writes start registers `0x00ff` and `0x00fe`.

Status reads check lock indicators at bank-1 `0x0088` and `0x0073`. They then derive relative strength from signed AGC, compute CNR from constellation-dependent constants and `intlog2`, and manage BER by reading the prior measurement when valid, restarting the BER counter through `0x0079`, and accumulating into `priv->post_bit_error`.

## Dependencies

This file depends on `cxd2820r_priv.h`, regmap, tuner callbacks installed on the frontend, math helpers, and the shared `struct cxd2820r_priv`. It is not standalone; all exported functions are internal to the CXD2820R compilation unit.

## Integration points

`cxd2820r_core.c` dispatches to these functions when `dtv_property_cache.delivery_system` is `SYS_DVBC_ANNEX_A`. The tuner driver must provide `set_params` and `get_if_frequency`. DVB userspace receives cable status and stats through the frontend property cache and legacy callbacks in the core file.

## Risks

- Tuning fails with `-EINVAL` if the tuner lacks `get_if_frequency`.
- Only Annex A is represented, so callers using other cable annexes must be normalized before dispatch.
- BER is accumulated across reads and retunes reset only `ber_running`, not necessarily all public counters.
- CNR formulas are hardware-specific and depend on modulation bits being valid after partial lock.

## Test/build signals

Build with the CXD2820R driver enabled. Runtime checks include successful DVB-C tune, valid IF frequency callback, FE lock from sync and TS bits, symbol-rate/modulation readback, relative strength updates, CNR in decibel scale after Viterbi/sync, and increasing post-bit-error counters when BER data is valid.
