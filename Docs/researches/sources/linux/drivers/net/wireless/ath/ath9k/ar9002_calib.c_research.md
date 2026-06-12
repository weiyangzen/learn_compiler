# Research: sources/linux/drivers/net/wireless/ath/ath9k/ar9002_calib.c

## Purpose

This file implements AR9002-family calibration support for ath9k. It manages periodic IQ mismatch, ADC gain, ADC DC offset, noise-floor, power-amplifier, carrier-leakage, and open-loop temperature compensation flows, then exposes them through hardware operation callbacks.

## Important APIs/Data Structures

- `ar9002_hw_attach_calib_ops()` installs calibration callbacks into `ath_hw_private_ops` and `ath_hw_ops`.
- `ar9002_hw_calibrate()` is the periodic calibration entry point exposed as `ops->calibrate`.
- `ar9002_hw_init_cal()` performs reset-time offset/carrier-leakage calibration, PA calibration, noise-floor setup, and per-calibration list construction.
- `enum ar9002_cal_types` defines bit flags for `ADC_GAIN_CAL`, `ADC_DC_CAL`, and `IQ_MISMATCH_CAL`.
- `struct ath9k_percal_data` instances describe each calibration's type, sample count, log-count limit, collection function, and post-processing function.
- Calibration state is stored in `struct ath_hw` fields such as `cal_list`, `cal_list_curr`, `cal_samples`, measurement accumulators, `supp_cals`, `pacal_info`, `initPDADC`, `PDADCdelta`, and optional `caldata`.

## Control Flow

- Attach flow in `ar9002_hw_attach_calib_ops()` wires `init_cal_settings`, `init_cal`, `setup_calibration`, and the public `calibrate` operation.
- `ar9002_hw_init_cal_settings()` chooses single-sample or multi-sample per-calibration descriptors based on hardware revision, and masks out unsupported calibrations for selected parts.
- `ar9002_hw_init_cal()` runs reset-time AGC/offset or carrier-leakage calibration, performs reset-time PA calibration, loads and starts noise-floor calibration, clears the calibration list, inserts supported per-calibrations for the active channel, and starts the first waiting calibration.
- Periodic `ar9002_hw_calibrate()` checks whether NF calibration is active, tracks pending long calibration in `caldata->cal_flags`, advances any running per-calibration through `ar9002_hw_per_calibration()`, starts another waiting per-calibration if appropriate, and performs long-interval NF/PA/temperature compensation work.
- Per-calibration execution writes `AR_PHY_CALMODE`, sets `AR_PHY_TIMING_CTRL4_DO_CAL`, collects hardware measurement registers after completion, accumulates samples, runs type-specific post-processing, marks `CalValid`, or times out after `AR9002_CAL_MAX_TIME`.

## Dependencies

- Local headers: `hw.h`, `hw-ops.h`, and `ar9002_phy.h`.
- Register and bitfield macros for calibration, ADC, TX power, analog, and AGC registers.
- Shared calibration helpers and macros such as `ath9k_hw_reset_calibration()`, `INIT_CAL`, `INSERT_CAL`, `ath9k_hw_wait()`, `ath9k_hw_getnf()`, `ath9k_hw_loadnf()`, and `ath9k_hw_start_nfcal()`.
- EEPROM callbacks for temperature slope, DAC high-power mode, and TX gain type.
- Kernel timing primitives such as `jiffies`, `time_after()`, and `msecs_to_jiffies()` for calibration timeout handling.

## Integration Points

- `ar9002_hw_attach_ops()` calls `ar9002_hw_attach_calib_ops()` so reset and periodic hardware paths use these routines.
- PHY initialization from `ar5008_phy.c` must run before these calibration routines because the calibration code assumes baseband, channel, and gain registers are already programmed.
- Noise-floor state integrates with channel state through `ah->caldata`, `NFCAL_PENDING`, `LONGCAL_PENDING`, and `ath9k_hw_loadnf()`.
- EEPROM data influences whether high-power PA calibration is skipped, how temperature compensation computes deltas, and which gain tables are updated.
- Revision predicates select substantially different flows for AR9271, AR9285, AR9287, AR9280, AR9100, and AR9160-class devices.

## Risks

- Calibration list state is cyclic and stateful. Incorrect `calState`, `calNext`, or `cal_list_curr` handling can stall periodic calibration or repeatedly run the wrong calibration.
- Measurement post-processing performs integer division and signed correction calculations from hardware counters. Guard conditions avoid some divide-by-zero cases, but coefficient range and sign handling remain sensitive.
- Long calibration is interleaved with pending NF and per-calibration work. Changes can accidentally starve NF calibration or start per-calibration while NF hardware work is still active.
- PA calibration saves and restores many analog registers. Missing a restore or applying the wrong revision-specific path can leave the radio in a bad transmit state.
- Timeout recovery marks a calibration waiting for later retry. That avoids blocking, but noisy environments or broken hardware may repeatedly defer useful calibration.

## Test/Build Signals

- Build signal: callback signatures and `struct ath9k_percal_data` initializers must match the ath9k hardware headers.
- Reset signal: `ar9002_hw_init_cal()` returning `true` means the reset-time AGC/carrier-leakage calibration completed and supported per-calibrations were queued.
- Periodic signal: `ar9002_hw_calibrate()` returning nonzero indicates no per-calibration remains pending; `0` means more work is expected.
- Debug signal: `CALIBRATE` debug messages report IQ/ADC sample collection, coefficient computation, calibration starts, and timeout paths.
- Hardware signal: successful NF history updates, stable PA/temperature compensation, and absence of repeated offset calibration timeout messages are the practical runtime indicators.
