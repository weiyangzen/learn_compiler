# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/rf.c

## Purpose
`rf.c` implements RF6052-specific RTL8723AE RF setup, bandwidth selection, and transmit-power programming. It converts EFUSE-derived CCK/OFDM/MCS power indexes and regulatory limits into BB/RF TXAGC register writes, and loads RF path table data.

## Important APIs and Data Structures
- `rtl8723e_phy_rf6052_set_bandwidth()` updates RF channel/bandwidth register cached in `rtlphy->rfreg_chnlval[0]`.
- `rtl8723e_phy_rf6052_set_cck_txpower()` writes CCK TXAGC values for RF paths A and B.
- `rtl8723e_phy_rf6052_set_ofdm_txpower()` computes and writes OFDM/MCS power values for six TXAGC register groups.
- `rtl8723e_phy_rf6052_config()` sets `rtlphy->num_total_rfpath` and delegates table loading.
- Helpers include `rtl8723e_phy_get_power_base()`, `get_txpower_writeval_by_reg()`, `_rtl8723e_write_ofdm_power_reg()`, and `_rtl8723e_phy_rf6052_config_parafile()`.

## Control Flow
Bandwidth control masks RF `RF_CHNLBW` cached value: 20 MHz sets the 0x0400 bits, and 20/40 clears them before writing RF path A.

CCK TX power starts with per-path power-level bytes. During active scan, it uses maximum values unless regulatory mode asks to keep normal levels. In normal operation, it repeats each path's level across four bytes and adds original offset table values for regulatory mode 0. It clamps every byte to `RF6052_MAX_TX_PWR`, then writes CCK register fields.

OFDM TX power computes `powerbase0` for legacy OFDM and `powerbase1` for MCS, with HT20 and legacy/HT differences from EFUSE. `get_txpower_writeval_by_reg()` applies regulatory modes 0-3, channel groups, customer limits, and dynamic BT high-power backoff. `_rtl8723e_write_ofdm_power_reg()` clamps values and writes A/B TXAGC registers, including companion byte writes for high MCS boundaries.

RF configuration sets one RF path for `RF_1T1R`, otherwise two, then for each path enables RF environment bits, configures 3-wire address/data lengths, calls `rtl8723e_phy_config_rf_with_headerfile()`, restores RF environment bits, and aborts on table load failure.

## Dependencies
- Includes local `reg.h`, `def.h`, `phy.h`, `rf.h`, and `dm.h`.
- Uses `struct rtl_phy`, `struct rtl_efuse`, and `rtlpriv->dm.dynamic_txhighpower_lvl`.
- Depends on RF/BB register access wrappers from `phy.c` and rtlwifi core.
- RF table data is loaded through `phy.c` from `table.c`.

## Integration Points
- `phy.c` calls RF6052 functions during RF config, bandwidth switching, and TX power setting.
- `hw.c` triggers the PHY/RF setup during hardware initialization and later channel changes.
- EFUSE parsing in `hw.c` supplies the TX power arrays used here.

## Risks
- Regulatory mode arithmetic is byte-packed and easy to underflow; dynamic high-power subtraction assumes values are large enough.
- The code processes RF path B in power calculations even though RTL8723AE is typically configured as 1T1R; incorrect path assumptions could write irrelevant registers.
- TX power register groups must align with table offsets captured in `phy.c`; table or index drift changes RF output power.
- Scan behavior can force max CCK power when regulatory mode is zero, which is sensitive for compliance.

## Test and Build Signals
- Build checks prototypes and constants from `rf.h`/`phy.h`.
- Runtime validation needs channel-by-channel TX power checks, scan behavior, 20/40 MHz bandwidth changes, BT coexistence high-power backoff, and RF table load success.
