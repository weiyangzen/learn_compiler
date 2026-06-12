# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723be/rf.h

## Purpose
This header declares the RTL8723BE RF6052 radio control API and the maximum transmit-power index used by the RF implementation.

## Important APIs/Data Structures
- `RF6052_MAX_TX_PWR` caps per-rate/per-path TX AGC bytes at `0x3f`.
- Declares bandwidth programming, CCK TX power programming, OFDM TX power programming, and RF configuration functions.
- All APIs take `struct ieee80211_hw *hw`, matching the rtlwifi HAL convention.

## Control Flow
The header has no executable flow. It exposes the functions implemented in `rf.c` to PHY/HAL code that initializes the radio, changes bandwidth, and updates transmit power.

## Dependencies
- Depends on declarations of `struct ieee80211_hw` and fixed-width types from the including context.
- Its implementation depends on `reg.h`, `phy.h`, `def.h`, and dynamic-management code, but this header keeps those details hidden.

## Integration Points
- Included by `rtl8723be/rf.c` and by other RTL8723BE modules that trigger RF configuration or TX power recalculation.
- Functions integrate with the wider rtlwifi HAL path through `rtl8723be/sw.c` operation tables and PHY channel operations.

## Risks
- The API exposes raw `u8 *` power arrays without length information; callers must supply at least one or two RF-path entries as expected by implementation loops.
- `RF6052_MAX_TX_PWR` must stay synchronized with hardware constraints used in `rf.c`.

## Test/Build Signals
- Build signal: prototypes must stay synchronized with `rf.c`.
- Runtime signal: no direct signal from the header; correctness is validated through successful RF initialization, bandwidth changes, and TX power programming.
