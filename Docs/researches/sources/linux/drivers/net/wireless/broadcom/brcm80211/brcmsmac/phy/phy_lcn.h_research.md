# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_lcn.h

## Purpose

`phy_lcn.h` defines the private persistent state block for the LCNPHY backend: `struct brcms_phy_lcnphy`. The common private PHY object in `phy_int.h` stores a pointer to this structure at `pi->u.pi_lcnphy`, and `phy_lcn.c` allocates, populates, updates, and frees it. The header has no function declarations; it is a data contract between the common PHY object and LCNPHY implementation code.

The structure captures calibration state, SROM-derived board parameters, temperature/vbat/TSSI settings, transmit-power table state, gain table offsets, PAPD-related values, IQ/LO calibration results, channel/filter choices, and ACI/noise bookkeeping specific to LCNPHY hardware.

## Important APIs/Data Structures

The only public item in this header is `struct brcms_phy_lcnphy`. Important field groups include:

- Calibration counters and triggers: `lcnphy_full_cal_channel`, `lcnphy_cal_counter`, `lcnphy_cal_temper`, and `lcnphy_recal`.
- SROM and RSSI inputs: `lcnphy_tr_isolation_*`, `lcnphy_rx_power_offset`, RSSI slope/offset fields for normal/low/high temperature, PA coefficients `lcnphy_pa0b*`, raw temperature sense, measured power, temperature slope/option/correction, frequency offset correction, and IQ calibration enable/swap flags.
- TSSI and transmit-power control: `lcnphy_tssi_tx_cnt`, `lcnphy_tssi_idx`, `lcnphy_tssi_npt`, `lcnphy_target_tx_freq`, `lcnphy_tx_power_idx_override`, `lcnphy_saved_tx_user_target`, `lcnphy_tx_power_offset`, `lcnphy_current_index`, `lcnphy_start_idx`, `lcnphy_final_idx`, and backoff fields.
- PAPD/gain state: PAPD RX gain controls, gain index table words, OFDM/DSSS gain index offsets, TR gain values, input power offset, medium/low gain values, PSAT fields, final PAPD calibration index, and local oscillator/gain override storage.
- Filter and calibration result state: CCK/OFDM digital filter type fields and embedded `struct lcnphy_cal_results`, which is defined in `phy_int.h`.
- ACI/noise state: `lcnphy_noise_samples`, `lcnphy_aci_stat`, and `lcnphy_aci_start_time`.

The header includes `types.h` and relies on `TXP_NUM_RATES` and `struct lcnphy_cal_results` being visible through include ordering in files that include both `phy_int.h` and `phy_lcn.h`.

## Control Flow

This header has no executable control flow. Its fields are driven by `phy_lcn.c` lifecycle:

- `wlc_phy_attach_lcnphy()` allocates the structure, stores it in `pi->u.pi_lcnphy`, initializes selected defaults, and calls SROM readout.
- `wlc_phy_txpwr_srom_read_lcnphy()` fills many SROM-derived fields such as RSSI offsets, PA coefficients, raw temperature data, measured power, temperature options, hardware IQ calibration flags, and MCS power offsets.
- `wlc_phy_init_lcnphy()` resets calibration counters and stores initial temperature calibration state.
- Transmit-power setup and recalculation update TSSI, NPT, current-index, saved target, and power-offset fields.
- TX/RX IQ/LO calibration updates `lcnphy_cal_results`.
- Watchdog/periodic calibration updates `lcnphy_cal_counter`, `lcnphy_cal_temper`, `lcnphy_full_cal_channel`, and current gain/index fields.
- `wlc_phy_detach_lcnphy()` frees the allocation.

## Dependencies

The structure depends on common type aliases from `types.h`, the internal rate count `TXP_NUM_RATES`, and the calibration-result type from `phy_int.h`. In practice it is included by `phy_cmn.c` and `phy_lcn.c` together with `phy_int.h`, so the dependency is satisfied by local include order rather than this header being independently complete.

Most fields correspond directly to hardware registers, SROM fields, PHY table entries, or calibration variables in `phy_lcn.c`. That implementation dependency is strong: field names are not abstract API names, but mirrors of LCNPHY behavior.

## Integration Points

The structure integrates LCN-specific state with the common `struct brcms_phy` via the union member `pi->u.pi_lcnphy`. Common code uses it in LCN RSSI computation, while the LCN backend uses it throughout attach, init, channel, power, calibration, and sensing code.

It also integrates SROM board data with runtime register programming. Values read once from `struct ssb_sprom` are stored here and later used for RSSI compensation, temperature power control, TSSI table generation, and calibration decisions.

The embedded `struct lcnphy_cal_results` integrates calibration producers and consumers: TX/RX IQ/LO routines store best coefficients and status, and later routines can reuse or report them without rereading hardware tables.

## Risks

- The header is not self-contained: it uses `TXP_NUM_RATES` and `struct lcnphy_cal_results` without defining or including their declarations directly. Include-order changes can break compilation.
- Many fields are narrow integer types holding register-derived or arithmetic values. Incorrect sign handling between raw 9-bit/10-bit hardware values and `s8`/`s16` fields can corrupt calibration decisions.
- Because the state block is allocated separately from `struct brcms_phy`, any LCN code that dereferences `pi->u.pi_lcnphy` before successful attach or after detach will fault.
- The structure stores both saved state and live hardware mirrors. If register writes bypass the mirror, later restoration or recalculation can use stale values.
- Arrays sized by `TXP_NUM_RATES` must remain synchronized with common transmit-power rate indexing.

## Test/Build Signals

Build signals include successful compilation of `phy_cmn.c` and `phy_lcn.c` with this header included after `phy_int.h`, proving that `TXP_NUM_RATES` and `struct lcnphy_cal_results` are visible. A self-contained include test would currently expose the implicit dependency.

Runtime signals include successful LCN attach allocation, SROM readout populating temperature/RSSI/power fields, init using the raw temperature and calibration counters, transmit-power control updating current index and offsets consistently, calibration routines setting `lcnphy_cal_results`, and detach freeing the block without later access.
