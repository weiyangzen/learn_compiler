# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x2/usb_phy.c

## Purpose
This file implements MT76x2U channel programming and periodic PHY calibration. It coordinates MAC stopping, MCU calibration commands, gain/power setup, bandwidth mapping, TSSI initialization, and delayed calibration work for USB devices.

## Important APIs/data structures
- `mt76x2u_phy_channel_calibrate()` performs one-time per-channel calibrations and marks `dev->cal.channel_cal_done`.
- `mt76x2u_phy_calibrate()` is the delayed work function that runs channel calibration, TSSI compensation, and channel-gain update under the mt76 mutex.
- `mt76x2u_phy_set_channel()` maps `cfg80211_chan_def` to hardware channel/bandwidth/group indices, programs PHY/RF state, invokes MCU channel setup and calibrations, and schedules periodic calibration.
- Local `ext_cca_chan[]` encodes extended CCA register mappings for channel group indices.

## Control flow
Channel setting clears the channel-cal-done flag, derives `bw`, `bw_index`, `ch_group_index`, and possibly adjusted center channel from the channel definition, reads RX gain, programs TX power registers/delay/power, sets band and bandwidth, writes extended CCA mapping, asks MCU to switch channel, initializes MCU gain, runs initial R/RC/RXDCOC calibrations when needed, writes AGC/TXOP/RXO/TXO defaults, and exits early during scan. Non-scan setup runs channel calibration with MAC already stopped, initializes AGC gain, optionally performs TSSI calibration, sets TSSI state, and schedules delayed calibration work.

## Dependencies
It includes `mt76x2u.h`, `eeprom.h`, and `../mt76x02_phy.h`. It depends on shared PHY helpers in `phy.c`, common MT76x02 PHY/MCU helpers, EEPROM access, channel-silent checks, scan state bits, and MAC stop/resume helpers.

## Integration points
`usb_main.c` calls `mt76x2u_phy_set_channel()` from the mt76 channel switch path. `usb_init.c` initializes `dev->cal_work` with `mt76x2u_phy_calibrate()`. Shared calibration/power helpers exported from `phy.c` provide most of the underlying RF register behavior.

## Risks
Bandwidth/channel-index arithmetic is easy to break for 40/80 MHz cases; bad indices program the wrong center channel or CCA mapping. Scan mode intentionally skips full calibration, so scan state must be correct. TSSI calibration is skipped on silent channels, which is necessary for DFS/quiet cases but means later compensation relies on state flags being reset correctly.

## Test/build signals
Build should resolve shared MT76x2 PHY symbols and common MT76x02 helpers. Runtime signals include successful channel switches across 20/40/80 MHz, no WARN for invalid 80 MHz group index, stable periodic calibration, correct behavior during scans, and no MCU calibration failures.
