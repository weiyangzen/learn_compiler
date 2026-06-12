# Research: sources/linux/drivers/net/wireless/mediatek/mt7601u/phy.c

## Purpose
This file manages MT7601U RF/BBP access, channel and bandwidth programming, RSSI conversion, temperature compensation, TSSI power tracking, AGC tuning, frequency calibration, and initial PHY calibration.

## Important APIs/data structures
- Public entry points include `mt7601u_phy_init()`, `mt7601u_phy_set_channel()`, `mt7601u_wait_bbp_ready()`, `mt7601u_bbp_set_bw()`, `mt7601u_phy_get_rssi()`, `mt7601u_phy_recalibrate_after_assoc()`, `mt7601u_phy_con_cal_onoff()`, `mt7601u_set_rx_path()`, `mt7601u_set_tx_dac()`, `mt7601u_agc_save()`, and `mt7601u_agc_restore()`.
- RF helpers use `MT_RF_CSR_CFG`; BBP helpers use `MT_BBP_CSR_CFG`.
- Calibration state is stored in `struct mt7601u_dev` fields such as `bw`, `chan_ext_below`, `raw_temp`, `curr_temp`, `dpd_temp`, `freq_cal`, `avg_rssi`, and TSSI fields.
- Tables from `initvals_phy.h` and EEPROM fields drive RF, BBP, and per-rate power programming.

## Control flow
Initialization reads PA mode registers, programs RF setup tables, runs `mt7601u_init_cal()`, and initializes delayed calibration work. Initial calibration reads boot temperature, runs MCU calibrations for R/TXDCOC/BW/LOFT/TXIQ/RXIQ/DPD, performs RX DC calibration, performs TSSI DC gain calibration, restores MAC control, and applies temperature compensation.

Channel changes cancel calibration work, take `hw_atomic_mutex`, compute bandwidth/control-channel placement, update RF frequency plan through MCU register writes, apply power and channel-14 BBP fixups, run VCO and bandwidth-filter calibration, update `dev->chandef`, and restart periodic calibration unless scanning. Periodic calibration tunes AGC, performs TSSI calibration, reads temperature if needed, applies temperature compensation, and reschedules. Connection calibration maintains beacon-derived frequency offset and adjusts RF register 12 while associated.

## Dependencies
The file depends on `mcu.h` for calibration commands, `eeprom.h` for board data, `trace.h` for RF/BBP/temp/frequency traces, `initvals_phy.h` for initialization tables, `regs.h` through `mt7601u.h`, and mac80211/cfg80211 channel definitions.

## Integration points
MAC and cfg80211 channel operations enter through `mt7601u_phy_set_channel()`. RX code can call `mt7601u_phy_get_rssi()` to turn RXWI gain fields into signal estimates. Association state drives `mt7601u_phy_con_cal_onoff()` and `mt7601u_phy_recalibrate_after_assoc()`. MCU command transport is required for bulk BBP/RF table writes and calibrations.

## Risks
Indirect RF/BBP access is stateful and guarded by `reg_atomic_mutex`; bypassing helpers can race or read stale values. Calibration is timing-sensitive and mixes direct register writes, MCU commands, sleeps, and delayed work. TSSI math contains saturation and sign handling that can affect transmit power. Channel-14 and HT40 handling are special cases and can regress regulatory or performance behavior.

## Test/build signals
Build requires symbols from EEPROM, MAC, MCU, and init table files. Runtime signals include successful BBP ready checks, channel changes without "invalid 40MHz channel" errors, stable periodic calibration, tracepoints for temperature/frequency adjustments, and association without repeated DPD/TSSI timeout messages.
