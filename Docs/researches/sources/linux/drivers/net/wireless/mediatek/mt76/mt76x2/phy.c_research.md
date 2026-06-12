# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x2/phy.c

## Purpose
This file contains shared MT76x2 PHY calibration and transmit-power helpers used by the MT76x2 PCI and USB variants. It programs BBP/RF gain registers, derives per-rate and per-chain transmit power from EEPROM/SAR/channel state, performs TSSI compensation, configures TX delay, and updates AGC/channel gain as RSSI changes.

## Important APIs/data structures
- `mt76x2_apply_gain_adj()` applies per-chain high-gain and AGC offsets from `dev->cal.rx.high_gain`.
- `mt76x2_phy_set_txpower_regs()` programs PA mode, ALC, RF gain correction, and PA mode configuration for 2 GHz versus 5 GHz and internal versus external PA.
- `mt76x2_phy_set_txpower()` computes `dev->rate_power`, `dev->target_power`, `dev->target_power_delta[]`, and `dev->mphy.txpower_cur`.
- `mt76x2_configure_tx_delay()` adjusts TX software timing and OFDM SIFS for band/bandwidth and external PA state.
- `mt76x2_phy_tssi_compensate()` sequences MCU TSSI compensation and optional DPD calibration.
- `mt76x2_phy_update_channel_gain()` uses average RSSI and low-gain thresholds to rewrite AGC/RXO registers.
- Key state lives in `struct mt76x02_dev`, especially `dev->cal`, `dev->mphy.chandef`, `dev->txpower_conf`, and EEPROM-derived `struct mt76x2_tx_power_info`.

## Control flow
Transmit power setup reads channel power data, applies bandwidth delta, adds rate offsets, clamps against configured/SAR power, derives base power, bounds chain gain into hardware limits, then writes hardware TX power through `mt76x02_phy_set_txpower()`. TSSI compensation alternates between trigger mode and read/compensate mode using `dev->cal.tssi_comp_pending`; after compensation it may request DPD once if internal PA and ED-TX state allow it. Channel gain update computes a low-gain tier from minimum average RSSI, reprograms AGC/RXO only when the tier changes or VGA needs adjustment, and clears false CCA counters.

## Dependencies
The file includes `mt76x2.h`, `eeprom.h`, `mcu.h`, and `../mt76x02_phy.h`. It depends heavily on mt76 register helpers (`mt76_rr`, `mt76_wr`, `mt76_rmw_field`, `FIELD_GET`, `FIELD_PREP`), EEPROM helpers (`mt76x2_get_power_info`, `mt76x2_get_rate_power`), common PHY helpers (`mt76x02_*`), and MCU calibration commands (`mt76x02_mcu_calibrate`, `mt76x2_mcu_tssi_comp`).

## Integration points
The functions are exported with `EXPORT_SYMBOL_GPL`, so bus-specific MT76x2 code can call them during channel changes, periodic calibration, and initialization. USB channel setup in `usb_phy.c` calls the TX power, gain, and delay helpers; PCI PHY code is expected to reuse the same shared routines.

## Risks
Most values are direct hardware constants, so incorrect band, bandwidth, external PA/LNA detection, or EEPROM parsing can degrade RF performance without obvious software failures. Power computation has several unit conversions and chain/base-power adjustments; mistakes can violate regulatory limits or reduce range. TSSI/DPD sequencing relies on pending flags and register bit polling, so stale calibration state can skip needed compensation.

## Test/build signals
Build coverage comes from compiling the MT76x2 driver objects that link these exported symbols. Runtime signals include successful association after channel changes, stable `txpower_cur`, absence of MCU calibration errors, sane RSSI/CCA behavior under strong and weak signal, and no DPD/TSSI timeout messages during periodic calibration.
