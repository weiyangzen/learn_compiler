# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x0/initvals_phy.h

## Purpose
This header supplies RF initialization, RF band/bandwidth switch, frequency-plan, SDM frequency-plan, SDM-channel, and external-PA tables used by MT76x0 PHY channel programming.

## Important APIs/data structures
Important arrays include `mt76x0_rf_central_tab[]`, `mt76x0_rf_2g_channel_0_tab[]`, `mt76x0_rf_5g_channel_0_tab[]`, `mt76x0_rf_vga_channel_0_tab[]`, `mt76x0_rf_bw_switch_tab[]`, `mt76x0_rf_band_switch_tab[]`, `mt76x0_frequency_plan[]`, `mt76x0_sdm_frequency_plan[]`, `mt76x0_sdm_channel[]`, and `mt76x0_rf_ext_pa_tab[]`. These use `struct mt76_reg_pair`, `struct mt76x0_rf_switch_item`, and `struct mt76x0_freq_item` from `phy.h`.

## Control flow
There is no executable logic in the header. `phy.c` consumes the tables in multiple passes: RF init applies central, 2 GHz, 5 GHz, VGA, bandwidth, and band defaults; channel setup selects a frequency-plan row by channel, optionally selects the SDM plan, writes PLL fields, then applies bandwidth/band/external-PA switch entries based on `bw_band` masks.

## Dependencies
It depends on `phy.h` for structure definitions and RF macros such as `MT_RF`, `RF_G_BAND`, `RF_A_BAND`, and `RF_BW_*`. It also depends on mt76 RF register access implemented in `phy.c`.

## Integration points
`mt76x0_phy_rf_init()` uses the initial RF tables during hardware initialization. `mt76x0_phy_set_chan_rf_params()` uses the channel and switching tables every time the channel definition changes. External PA entries are applied only when EEPROM/mt76x02 capability helpers report an external PA for the active band.

## Risks
These are RF tuning constants with high hardware sensitivity. Incorrect PLL fields can tune the wrong frequency. Incorrect switch masks can apply 2 GHz settings on 5 GHz or the wrong bandwidth. Missing SDM-channel coverage can choose the wrong PLL mode. External PA table errors can damage transmit quality or regulatory compliance by misconfiguring gain paths.

## Test/build signals
Compile signals are limited to type/register availability. Runtime testing should include channel changes across all listed 2 GHz and 5 GHz channels, 20/40/80 MHz operation, external-PA devices, RSSI/gain stability, successful VCO calibration, and regulatory transmit-power verification.
