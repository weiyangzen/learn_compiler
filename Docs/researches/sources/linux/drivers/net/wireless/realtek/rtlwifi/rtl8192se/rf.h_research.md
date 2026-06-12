# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192se/rf.h

## Purpose
This header exposes the RTL8192SE RF6052 control surface to the rest of the chip driver and defines the maximum RF TX power index used by RF power programming.

## Important APIs/Data Structures
- `RF6052_MAX_TX_PWR` caps TX power indices at `0x3f`.
- Function prototypes cover RF configuration, CCK/OFDM TX power programming, and RF bandwidth switching.
- The APIs use `struct ieee80211_hw *` as the mac80211/rtlwifi device handle and pass channel, bandwidth, and power-level values as compact `u8` inputs.

## Control Flow
The header has no runtime control flow. It declares functions implemented in `rf.c` so PHY and dynamic-management code can call them during initialization and channel/power changes.

## Dependencies
It relies on `struct ieee80211_hw` and integer types being visible from including files, typically through `../wifi.h` or other rtlwifi headers included before it.

## Integration Points
`phy.c` and related chip setup code use these declarations to configure RF6052. The TX power APIs are part of the channel-switch and dynamic TX power integration path, while `rtl92s_phy_rf6052_config` is part of hardware initialization.

## Risks
The header does not validate channel, bandwidth, or power array length; callers must satisfy the assumptions in `rf.c`. The `RF6052_MAX_TX_PWR` cap must stay consistent with hardware and any table data that feeds TX AGC settings.

## Test/Build Signals
Compile success confirms prototype consistency with `rf.c` callers. Runtime validation comes indirectly from successful RF initialization and correct TX power behavior on RTL8192SE hardware.
