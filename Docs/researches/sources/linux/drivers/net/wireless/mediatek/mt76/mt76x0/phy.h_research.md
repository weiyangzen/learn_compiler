# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x0/phy.h

## Purpose
This header defines MT76x0 RF band/bandwidth masks, RF register address helpers, RF bit masks, and table item structures used by `phy.c` and initialization-value headers.

## Important APIs/data structures
RF band masks include `RF_G_BAND`, `RF_A_BAND`, `RF_A_BAND_LB`, `RF_A_BAND_MB`, `RF_A_BAND_HB`, and `RF_A_BAND_11J`. Bandwidth masks include `RF_BW_20`, `RF_BW_40`, `RF_BW_10`, and `RF_BW_80`. `MT_RF(bank, reg)`, `MT_RF_BANK(offset)`, and `MT_RF_REG(offset)` encode/decode RF register addresses. Bit masks cover VCO calibration, PLL denominator/K fields, SDM reset/MASH/bypass fields, ISO/PFD/clock/XO fields.

Data structures include `struct mt76x0_bbp_switch_item`, `struct mt76x0_rf_switch_item`, `struct mt76x0_freq_item`, `struct mt76x0_rate_pwr_item`, and `struct mt76x0_rate_pwr_tab`. These describe BBP register switches, RF register switches, PLL frequency-plan rows, and rate-power table rows.

## Control flow
The header contains no executable flow. It provides the encoding and structure definitions that let `phy.c` interpret static tables from `initvals.h` and `initvals_phy.h`.

## Dependencies
It depends on Linux bit macros and on `struct mt76_reg_pair` from mt76 common headers included before or alongside it. The constants are coupled to MT76x0 RF/BBP register layouts.

## Integration points
`initvals.h` uses `struct mt76x0_bbp_switch_item`; `initvals_phy.h` uses RF switch and frequency structures plus the RF macros; `phy.c` uses all of these to access RF banks, apply masks, and select channel parameters.

## Risks
Address encoding must match RF CSR and MCU RF memory-map expectations. If bank/reg extraction changes, every RF access can target the wrong register. Band and bandwidth masks are combined in table matching, so overlapping or incorrect bits can cause wrong table entries to apply.

## Test/build signals
Compile signals catch missing struct fields or macros in table headers. Runtime signals are correct RF register access, successful channel tuning, no RF timeout warnings, and stable operation across all supported band/width combinations.
