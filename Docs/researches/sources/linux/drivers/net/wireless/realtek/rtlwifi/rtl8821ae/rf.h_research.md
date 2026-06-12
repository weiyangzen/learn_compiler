# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/rf.h

## Purpose
`rf.h` is the public RF interface for the RTL8821AE RF6052 support code. It exposes radio bandwidth, CCK/OFDM transmit-power, and RF configuration entry points to the rest of the chip driver.

## Important APIs/data structures
- Constant:
  - `RF6052_MAX_TX_PWR`: maximum per-rate transmit-power byte value, `0x3f`.
- Function declarations:
  - `rtl8821ae_phy_rf6052_set_bandwidth()`
  - `rtl8821ae_phy_rf6052_set_cck_txpower()`
  - `rtl8821ae_phy_rf6052_set_ofdm_txpower()`
  - `rtl8821ae_phy_rf6052_config()`
- Data types are inherited from rtlwifi/mac80211 context:
  - `struct ieee80211_hw`
  - `u8`
  - `bool`

## Control flow
- This header has no executable control flow. It defines the compile-time boundary through which PHY/HW code can invoke RF setup and power programming implemented in `rf.c`.

## Dependencies
- Requires prior availability of kernel integer types and `struct ieee80211_hw` declarations from including translation units.
- The declared functions depend at link time on `rf.c`.

## Integration points
- Included by RTL8821AE PHY/HW/DM source files that need RF configuration or transmit-power control.
- The maximum power constant is shared with implementation code that clamps packed AGC values.

## Risks
- Prototype changes must stay synchronized with `rf.c` and all call sites.
- `RF6052_MAX_TX_PWR` is a hardware limit; changing it affects regulatory and safety-sensitive TX power behavior.
- The functions accept raw pointer power arrays, so callers and implementation must agree on path ordering and minimum array length.

## Test/build signals
- Successful driver compilation validates symbol declarations against `rf.c`.
- Link errors for `rtl8821ae_phy_rf6052_*` indicate implementation/prototype drift.
- Runtime coverage comes indirectly from RF initialization, channel bandwidth changes, and TX power setup paths.
