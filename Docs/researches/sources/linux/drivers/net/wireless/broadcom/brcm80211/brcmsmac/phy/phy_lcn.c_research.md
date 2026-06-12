# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_lcn.c

## Purpose

`phy_lcn.c` is the LCNPHY backend for the Broadcom `brcmsmac` PHY layer. It implements the hardware-specific sequences for BCM2064/LCN PHY initialization, channel tuning, transmit power control, TSSI and temperature/vbat sensing, TX/RX IQ and LO calibration, tone/sample playback, gain table programming, radio register initialization, and periodic calibration. It is selected by `phy_cmn.c` when the probed PHY type is LCN and installs its entry points through `wlc_phy_attach_lcnphy()`.

The file is register- and table-heavy. Most operations are direct PHY/radio register sequences or reads/writes to LCNPHY table IDs through the common table helpers.

## Important APIs/Data Structures

- Local data structures include `struct lcnphy_txgains`, `struct lcnphy_rx_iqcomp`, `struct lcnphy_spb_tone`, `struct lcnphy_unsign16_struct`, `struct lcnphy_iq_est`, `struct lcnphy_sfo_cfg`, and calibration enums for IQ/LO and PAPD-style flows.
- Static lookup tables include IQ calibration gain ladders, sample-playback tone tables, radio register save lists, temperature-sense register save lists, RX IQ calibration radio registers, 23-bit gain code tables, RSSI gain-offset tables, channel tuning data for BCM2064, BCM2064 radio initialization tables, and TX digital filter coefficients.
- `wlc_lcnphy_write_table()` and `wlc_lcnphy_read_table()` adapt common table helpers to LCN table address/data registers `0x455`, `0x457`, and `0x456`.
- Attach/lifecycle entry points are `wlc_phy_attach_lcnphy()`, `wlc_phy_detach_lcnphy()`, `wlc_phy_init_lcnphy()`, and `wlc_phy_cal_init_lcnphy()`.
- Channel and radio entry points include `wlc_phy_chanspec_set_lcnphy()` and `wlc_2064_vco_cal()`.
- Transmit-power entry points include `wlc_lcnphy_set_tx_pwr_ctrl()`, `wlc_lcnphy_txpower_recalc_target()`, `wlc_phy_txpower_recalc_target_lcnphy()`, `wlc_lcnphy_tx_pwr_update_npt()`, `wlc_lcnphy_set_tx_pwr_by_index()`, `wlc_phy_tpc_isenabled_lcnphy()`, `wlc_lcnphy_get_tssi()`, and `wlc_lcnphy_tx_power_adjustment()`.
- Calibration entry points include `wlc_lcnphy_calib_modes()`, TX IQ/LO helpers (`wlc_lcnphy_set_tx_iqcc()`, `wlc_lcnphy_get_tx_iqcc()`, `wlc_lcnphy_set_tx_locc()`, `wlc_lcnphy_get_tx_locc()`), RX IQ calibration helpers, and temperature/vbat sensing functions.
- Tone/test helpers include `wlc_lcnphy_start_tx_tone()`, `wlc_lcnphy_stop_tx_tone()`, `wlc_lcnphy_tx_pu()`, and `wlc_lcnphy_deaf_mode()`.

The file's persistent private state is `struct brcms_phy_lcnphy`, allocated in `wlc_phy_attach_lcnphy()` and stored at `pi->u.pi_lcnphy`. Common fields in `struct brcms_phy` are also heavily used for shared power, channel, board, and calibration state.

## Control Flow

Attach begins in `wlc_phy_attach_lcnphy()`. It allocates `struct brcms_phy_lcnphy`, enables hardware power-control capability unless `BFL_NOPA` is set, records the ALP clock, installs LCN-specific callbacks into `pi->pi_fptr`, reads SROM power/calibration data with `wlc_phy_txpwr_srom_read_lcnphy()`, and adjusts hardware/temperature power-control capability for LCN revision 1.

Initialization enters through `wlc_phy_init_lcnphy()`, called by common `wlc_phy_init()`. The function resets calibration counters, configures AFE clocks, initializes baseband tables and registers, initializes BCM2064 radio registers, initializes TX power control on 2 GHz, applies the current channel, programs chipcommon controls, applies FEM-specific fixed power when temperature control requires it, initializes AGC temperature offsets, enables TX power control, sets noise sample defaults, and triggers PHY-init calibration through `wlc_lcnphy_calib_modes(PHY_PERICAL_PHYINIT)`.

Channel changes enter `wlc_phy_chanspec_set_lcnphy()`. It stores the chanspec through the common setter, applies channel-specific tweaks, tunes the BCM2064 radio, toggles AFE powerdown, writes SFO center values from `lcnphy_sfo_cfg[channel - 1]`, chooses channel 14 versus other 2 GHz TX IIR filters, selects FEM/non-FEM filters, and refreshes TSSI setup if TSSI power control is active.

Transmit-power control has two modes: TSSI-based hardware control and temperature-based control. `wlc_lcnphy_set_tx_pwr_ctrl()` normalizes requested modes through `wlc_lcnphy_set_tx_pwr_ctrl_mode()`, toggles PHY control bits, preserves or updates NPT/TSSI state, recalculates target tables when entering hardware control, and either enables hardware control or forces software gain override. `wlc_phy_txpower_recalc_target_lcnphy()` is the common-layer callback that runs temperature-based adjustment or temporarily disables TSSI hardware control to rebuild target tables.

Calibration is split into periodic full calibration, glacial timer calibration, and temperature-based adjustment. `wlc_lcnphy_calib_modes()` dispatches by reason: PHY init/full calibration runs `wlc_lcnphy_periodic_cal()`, watchdog may trigger `wlc_lcnphy_glacial_timer_based_cal()` based on temperature delta/counter thresholds, and `LCNPHY_PERICAL_TEMPBASED_TXPWRCTRL` updates the current TX power index. Periodic calibration suspends the MAC when needed, enters deaf mode, recalibrates TX power table IQ/LO, optionally performs RX IQ calibration, rebuilds TSSI-to-dBm tables, restores TX power index/control mode, exits deaf mode, and resumes the MAC.

TX IQ/LO calibration uses both hardware and software flows. `wlc_lcnphy_tx_iqlo_cal()` sets up loopback, writes IQLOCAL calibration tables, runs command sequences, waits for IQ calibration completion, and stores best coefficients. `wlc_lcnphy_tx_iqlo_soft_cal_full()` performs iterative sample-capture optimization through `wlc_lcnphy_a1()` when hardware IQ calibration is not enabled.

## Dependencies

The file includes Linux kernel helpers (`kernel.h`, `delay.h`, `cordic.h`), Broadcom PMU/D11/shim headers, local math support (`phy_qmath.h`), public/private PHY headers (`phy_hal.h`, `phy_radio.h`, `phy_lcn.h`), and LCN PHY table definitions (`phytbl_lcn.h`).

It depends on common helpers from `phy_cmn.c` for PHY/radio register access, table access, dummy transmit, bit-count/dB helpers, channel state, transmit-power target calculation, antenna diversity, and MAC/shared-memory interaction through the shim. It depends on radio register names from `phy_radio.h`, board flags from broader Broadcom headers, and SROM fields from `pi->d11core->bus->sprom`.

Math dependencies include Linux `cordic_calc_iq()` for tone generation and `phy_qmath` helpers for logarithmic RF power table construction.

## Integration Points

The main integration point is `wlc_phy_attach_lcnphy()`, which installs callbacks consumed by `phy_cmn.c`: `init`, `calinit`, `chanset`, `txpwrrecalc`, TX IQ/LO accessors, radio LOFT accessor, and `detach`. Common watchdog code calls `wlc_lcnphy_calib_modes()`, common RSSI/noise code relies on LCN gain-offset and `wlc_lcnphy_deaf_mode()`, and common transmit-power reporting calls `wlc_lcnphy_get_tssi()` and `wlc_phy_tpc_isenabled_lcnphy()`.

The file integrates with D11 microcode and hardware through shared memory, sample collection registers, PHY tables such as `LCNPHY_TBL_ID_TXPWRCTL`, `LCNPHY_TBL_ID_IQLOCAL`, `LCNPHY_TBL_ID_RFSEQ`, and radio registers under the BCM2064 namespace. It integrates with board data by reading SROM PA coefficients, power offsets, RSSI parameters, temperature-sense options, antenna availability, and FEM/PA flags.

## Risks

- Many functions save and restore register state manually. Missed restore paths after timeouts or allocation failures can leave PHY/radio blocks in loopback, deaf, override, or power-control-disabled states.
- Several routines suspend the MAC conditionally. Early returns inside suspended sections would risk leaving the MAC disabled; most current flows are structured to restore, but this is a high-risk area.
- `wlc_phy_chanspec_set_lcnphy()` indexes `lcnphy_sfo_cfg[channel - 1]`, so unexpected channel numbers can read outside the table.
- Calibration code uses fixed register values, revision checks, and boardflag branches. Unsupported board revisions or radio revisions can be misprogrammed even when the PHY type matches.
- `wlc_lcnphy_start_tx_tone()` fills a fixed `data_buf[64]` based on computed `num_samps`; unusual tone frequency/bandwidth combinations must keep sample count within that buffer.
- Temperature and TSSI power-control paths share current index, override, NPT, and table state. Mode transitions are sensitive to stale `lcnphy_current_index`, `lcnphy_tssi_idx`, and table contents.
- Some helper code is intentionally empty or minimal, such as `wlc_phy_cal_init_lcnphy()` and `wlc_lcnphy_temp_adj()`, which may surprise callers expecting active calibration initialization.

## Test/Build Signals

Build signals include successful resolution of LCN table symbols from `phytbl_lcn.h`, radio register macros from `phy_radio.h`, common helper prototypes from `phy_int.h`, and SROM/boardflag fields from the bus headers. Compiler warnings around large stack arrays, signed shifts, or narrowing register values are worth reviewing because this file performs many bit-level conversions.

Runtime signals include successful LCN attach allocating `pi_lcn`, init programming baseband/radio tables without WARN paths, channel changes tuning BCM2064 and selecting the expected filters, transmit-power mode toggles preserving/restoring current power index, TSSI reads returning nonzero only when valid, watchdog calibration updating `phy_lastcal`, and TX/RX IQ calibration leaving tone/deaf/override state cleared afterward.
