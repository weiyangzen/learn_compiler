# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/rf.h

## Purpose
`rf.h` declares the RF6052 helper API used by RTL8723AE PHY code and defines the maximum per-byte TX power value.

## Important APIs and Data Structures
- `RF6052_MAX_TX_PWR` caps TX power byte values at `0x3F`.
- `rtl8723e_phy_rf6052_set_bandwidth()` programs RF bandwidth.
- `rtl8723e_phy_rf6052_set_cck_txpower()` programs CCK TX power.
- `rtl8723e_phy_rf6052_set_ofdm_txpower()` programs OFDM/MCS TX power for a channel.
- `rtl8723e_phy_rf6052_config()` initializes RF paths from parameter tables.

## Control Flow
The header has no executable flow. It publishes the RF functions implemented by `rf.c`.

## Dependencies
- Requires `struct ieee80211_hw`, `u8`, and `bool` types from include context.
- Implementation depends on `phy.h`, `reg.h`, and rtlwifi RF access helpers.

## Integration Points
- Included by `phy.c` for RF setup and TX power calls.
- Included by `rf.c` for implementation consistency.

## Risks
- Raising `RF6052_MAX_TX_PWR` can affect regulatory compliance and hardware limits.
- Prototype drift would break `phy.c` at build time.

## Test and Build Signals
- Compile confirms signature consistency.
- Runtime behavior is validated through RF config, TX power, and bandwidth tests in `rf.c`/`phy.c`.
