# Research: sources/linux/drivers/media/dvb-frontends/stv0900_sw.c

## Purpose

`stv0900_sw.c` implements the software acquisition, blind-search, lock-validation, standard-detection, and post-lock tracking logic for the STV0900 satellite demodulator driver. It programs the demodulator/tuner around a requested frequency, symbol rate, search range, FEC, search standard, and search algorithm, then reports whether the signal is absent, out of range, carrier-only, no data, or fully locked.

The file is centered on `stv0900_algo()`, the exported acquisition entry point. Supporting routines compute register encodings for symbol rate and carrier offset, tune search loops, inspect AGC/timing/header/FEC/transport-stream status, derive result metadata, and apply hardware-generation-specific workarounds.

## Important APIs/Data Structures

- `s32 shiftx(s32 x, int demod, s32 shift)` is a utility used by `stv0900_reg.h` macros. It maps P1 register/field constants to the other demodulator by subtracting a fixed offset when `demod == 1`.
- `int stv0900_check_signal_presence(struct stv0900_internal *intp, enum fe_stv0900_demod_num demod)` reads carrier offset and AGC2 integrator registers to decide whether the current search likely has no signal.
- `enum fe_stv0900_tracking_standard stv0900_get_standard(struct dvb_frontend *fe, enum fe_stv0900_demod_num demod)` decodes `HEADER_MODE` and `DSS_DVB` into DVB-S2, DVB-S1, DSS, or unknown tracking standards.
- `enum fe_stv0900_signal_type stv0900_algo(struct dvb_frontend *fe)` is the top-level search routine. It returns signal classification and updates `intp->result[demod]`.

Key internal helpers include:

- Software carrier search: `stv0900_get_sw_loop_params()`, `stv0900_search_carr_sw_loop()`, and `stv0900_sw_algo()`.
- Symbol-rate conversion: `stv0900_get_symbol_rate()`, `stv0900_set_symbol_rate()`, `stv0900_set_max_symbol_rate()`, and `stv0900_set_min_symbol_rate()`.
- Timing/carrier measurements: `stv0900_get_timing_offst()`, `stv0900_check_timing_lock()`, `stv0900_get_carr_freq()`, and `stv0900_carrier_width()`.
- Lock handling: `stv0900_get_lock_timeout()`, `stv0900_get_fec_lock()`, `stv0900_wait_for_lock()`, and `stv0900_get_demod_cold_lock()`.
- Viterbi/FEC setup: `stv0900_set_viterbi_acq()`, `stv0900_set_viterbi_tracq()`, `stv0900_set_viterbi_standard()`, and `stv0900_get_vit_fec()`.
- Blind search: `stv0900_blind_check_agc2_min_level()`, `stv0900_search_srate_coarse()`, `stv0900_search_srate_fine()`, and `stv0900_blind_search_algo()`.
- Result and tracking: `stv0900_get_signal_params()`, `stv0900_track_optimization()`, `stv0900_set_dvbs1_track_car_loop()`, `stv0900_set_dvbs2_rolloff()`, and `stv0900_dvbs1_acq_workaround()`.

The main data structures are not defined in this file but are used throughout:

- `struct dvb_frontend` carries DVB frontend state and tuner callbacks.
- `struct stv0900_state` is retrieved from `fe->demodulator_priv` and provides `state->internal` plus the selected demodulator.
- `struct stv0900_internal` holds shared chip state including `chip_id`, `mclk`, `demod_mode`, per-demodulator search parameters (`freq`, `symbol_rate`, `srch_range`, `srch_algo`, `srch_standard`, `fec`, `srch_iq_inv`, `tuner_type`, `bw`) and `result[]`.
- `struct stv0900_signal_info` is filled by `stv0900_get_signal_params()` with detected frequency, symbol rate, FEC, standard, modcode, pilot, frame length, rolloff, spectrum inversion, and modulation.

## Control Flow

`stv0900_algo()` follows this high-level flow:

1. Reset/search preparation: assert hardware reset bits, put the demodulator into an initial state, choose correlation settings by `chip_id`, compute demod/FEC timeouts, and program symbol-rate/timing defaults.
2. Search-mode setup: blind search uses a broad bandwidth and a 1 Msps initial symbol rate; normal search programs exact symbol-rate bounds, bandwidth derived from rolloff, and KREFTMG/timing settings based on chip revision and cold/warm mode.
3. Tuner setup: call the internal tuner path when `tuner_type[demod] == 3`, otherwise use frontend tuner operations through `stv0900_set_tuner()`.
4. AGC/power gate: read AGCIQ and I/Q power; if there is no AGC1 and low baseband power, return `STV0900_NOAGC1`.
5. Program spectrum inversion and requested standard with `stv0900_set_search_standard()`, then start hardware search for non-blind searches.
6. Dispatch acquisition by algorithm: `STV0900_BLIND_SEARCH` calls `stv0900_blind_search_algo()`, cold start calls `stv0900_get_demod_cold_lock()`, and warm start waits directly for demod lock.
7. Cold-start fallback: for non-low-symbol-rate cold starts, timing lock can trigger the software carrier search loop in `stv0900_sw_algo()`.
8. If demod lock succeeds, collect signal parameters and require range validation.
9. Optimize tracking, toggle reset bits for chip-generation quirks, wait for FEC and TS FIFO lock, set final error-meter registers, and mark `result[demod].locked`.
10. If lock/final data validation fails, report no data unless a legacy DVB-S1 spectrum-inversion workaround is attempted for older chips.

Blind search has its own nested flow. It first scans for an AGC2 minimum; if the threshold passes, it iterates KREFTMG values, runs a coarse timing/symbol-rate search over tuner offsets, refines symbol-rate bounds around the coarse estimate, and waits for demod lock. It aborts early on repeated coarse failures or AGC overflow.

Cold search also has a two-stage path. It first tries a direct demod lock. High symbol rates use a timing-lock check before restarting the demodulator. Lower symbol rates scan tuner/carrier offsets in an alternating direction pattern, with different behavior for older chips versus cut 3.0 and later.

## Dependencies

- Includes `stv0900.h`, `stv0900_reg.h`, and `stv0900_priv.h`.
- Relies heavily on register helpers and utilities declared elsewhere: `stv0900_read_reg()`, `stv0900_write_reg()`, `stv0900_get_bits()`, `stv0900_write_bits()`, `stv0900_get_demod_lock()`, `stv0900_start_search()`, `stv0900_set_tuner()`, `stv0900_set_bandwidth()`, `stv0900_set_tuner_auto()`, `stv0900_get_freq_auto()`, `stv0900_get_optim_carr_loop()`, `stv0900_get_optim_short_carr_loop()`, `stv0900_activate_s2_modcod()`, `stv0900_activate_s2_modcod_single()`, and `stv0900_stop_all_s2_modcod()`.
- Uses register/field aliases from `stv0900_reg.h`; many aliases depend on the local variable name `demod`.
- Uses Linux kernel timing and utility APIs such as `msleep()` and `abs()`, plus DVB frontend tuner callbacks through `fe->ops.tuner_ops.get_frequency`.
- Uses driver enums and constants such as `STV0900_BLIND_SEARCH`, `STV0900_COLD_START`, `STV0900_WARM_START`, `STV0900_SEARCH_DVBS1`, `STV0900_SEARCH_DVBS2`, `STV0900_AUTO_SEARCH`, `STV0900_DVBS2_FOUND`, `STV0900_DVBS_FOUND`, `STV0900_RANGEOK`, `STV0900_NODATA`, and modulation/FEC constants.

## Integration Points

- The top-level integration point is `stv0900_algo()`, which is the acquisition engine called by frontend tuning code after search parameters have been staged in `struct stv0900_internal`.
- `stv0900_get_standard()` is a public helper within the driver for interpreting current hardware header-detection state.
- `shiftx()` integrates with `stv0900_reg.h` and is required for any translation unit using the demodulator-relative aliases in that header.
- The file writes to tuner and demodulator configuration registers, so it sits between DVB frontend requests, tuner operations, and low-level I2C register access.
- `stv0900_get_signal_params()` updates `intp->result[demod]`, which later status/readout paths can expose to DVB callers.
- Post-lock operations configure Viterbi, DVB-S2 rolloff, error counters, packet delimiter lock, and transport stream output readiness, linking acquisition to BER/status reporting and TS delivery.

## Risks

- Hardware revision branching is dense. Many register values differ for `chip_id` ranges `0x10`, `0x11`, `0x12`, `<= 0x20`, `>= 0x20`, and `>= 0x30`; regressions may only appear on one silicon cut.
- Arithmetic uses integer scaling and shifts around `mclk`, symbol rate, and carrier offsets. Division by small derived values, truncation, overflow, or sign conversion mistakes can change search windows and timeouts.
- The software carrier search loop depends on both lock and no-signal heuristics. Overly aggressive AGC2/carrier offset thresholds can prematurely abort valid weak signals or waste time on absent ones.
- Several functions temporarily overwrite hardware state and then restore it, such as timing-lock checks and tracking optimization. Early exits or missed restores would leave the demodulator in a bad acquisition state.
- `REGx()`/`FLDx()` aliases from the header depend on a local `demod` variable. Most functions satisfy this convention, but the coupling is implicit and fragile during refactoring.
- The code mixes tuner retuning, demodulator resets, sleeps, and status polling. Timing-sensitive behavior is difficult to validate without real hardware and signal conditions.
- Legacy DVB-S1 acquisition workaround and spectrum inversion handling are restricted by chip revision and search inversion settings; changes here can alter compatibility with older frontends.

## Test/Build Signals

- Build signals: this file should compile with the STV0900 driver headers and must resolve all register aliases, enums, helper functions, and DVB frontend types.
- Basic runtime signal: tune a known DVB-S/S2 transponder and confirm `stv0900_algo()` returns `STV0900_RANGEOK`, sets `intp->result[demod].locked`, and produces `TSFIFO_LINEOK`.
- Negative runtime signals: no RF or out-of-range frequencies should classify as `STV0900_NOAGC1`, `STV0900_NOCARRIER`, `STV0900_NODATA`, or out-of-range rather than false lock.
- Coverage should include blind, cold, and warm search paths; low and high symbol rates; DVB-S1, DSS, DVB-S2, and auto standard searches; normal and swapped spectrum inversion; both demodulators; and multiple chip revisions.
- Hardware trace points worth checking are AGC2 integrator values, `HEADER_MODE`, `TMGLOCK_QUALITY`, `LOCKEDVIT`, `PKTDELIN_LOCK`, `TSFIFO_LINEOK`, detected carrier offset, and final symbol rate.
- I did not run a kernel build or hardware test for this research task; validation here is static source inspection of the listed file and its directly included register map.
