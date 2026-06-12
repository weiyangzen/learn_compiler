# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x0/phy.c

## Purpose
This file implements MT76x0 PHY and RF control: RF register access, BBP readiness, RF/BBP channel programming, antenna selection, bandwidth setup, transmit-power setup, TSSI and temperature compensation, calibration work, and initial RF setup.

## Important APIs/data structures
Exported functions are `mt76x0_phy_wait_bbp_ready()`, `mt76x0_phy_set_txpower()`, `mt76x0_phy_calibrate()`, `mt76x0_phy_set_channel()`, and `mt76x0_phy_init()`. Internal RF accessors include `mt76x0_rf_csr_wr()`, `mt76x0_rf_csr_rr()`, `mt76x0_rf_wr()`, `mt76x0_rf_rr()`, and RMW helpers. Table-driven setup uses arrays from `initvals.h` and `initvals_phy.h`, with structures from `phy.h`. Calibration state lives in `dev->cal`, `dev->rate_power`, `dev->target_power`, and `dev->mphy.chandef`.

## Control flow
RF access dispatches by bus: USB uses MCU register-pair operations against `MT_MCU_MEMMAP_RF`, while MMIO uses RF CSR polling and writes. PHY initialization sets up delayed calibration work, selects antennas from EEPROM, initializes RF tables with chip-specific patches, and configures RX/TX DAC paths.

Channel setup computes RF band/bandwidth and center-channel adjustment from `cfg80211_chan_def`, programs BBP bandwidth, mt76x02 bandwidth/band state, CCA mapping, band-specific RF defaults, PLL/frequency-plan registers, Japan channel 14 filtering, RX gain, BBP switch parameters, and VCO enable. If not scanning, it initializes AGC, runs calibration, sets transmit power, and queues calibration work.

Calibration includes power-on MCU R/VCO/TSSI-DC/full/LC/RXDCOC flows, periodic gain adjustment, TSSI ADC calibration and delta-power computation when TSSI is enabled, or temperature sensing and VCO/full recalibration when TSSI is disabled.

## Dependencies
The file depends on `mt76x0.h`, `mcu.h`, `eeprom.h`, `phy.h`, `initvals.h`, `initvals_phy.h`, and `../mt76x02_phy.h`. It uses mt76 register helpers, mac80211 channel structures, EEPROM power/gain helpers, mt76x02 PHY/MAC/calibration helpers, MCU calibration commands, and delayed work APIs.

## Integration points
`init.c` calls `mt76x0_phy_init()` during hardware initialization. `main.c` calls `mt76x0_phy_set_channel()` and `mt76x0_phy_set_txpower()` from mac80211 config paths. `pci.c` calls `mt76x0_phy_calibrate()` when starting the device. EEPROM parsing feeds frequency, temperature, LNA, and power data into this file.

## Risks
RF register access can time out or race with removal; functions guard `MT76_REMOVED` and use `phy_mutex` for CSR access. Channel programming is table-heavy and sensitive to band, width, center-channel, and SDM selection. TSSI math includes signed fixed-point calculations and saturation logic; small changes can shift transmit power. Calibration is skipped on MT7630, so chip predicates must remain accurate. Workqueue rescheduling must be canceled by bus stop paths to avoid hardware access after stop/remove.

## Test/build signals
Runtime signals include BBP version logs, no RF read/write timeout errors, successful association after channel changes, stable txpower across SAR/power changes, no calibration firmware timeouts, and stable RSSI/AGC over time. Testing should cover USB and MMIO paths, 2 GHz/5 GHz, 20/40/80 MHz, scanning channel changes, TSSI-enabled and disabled EEPROMs, MT7610E, MT7630, and external PA configurations.
