# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/rf.h

## Purpose

`rf.h` declares the RTL8188EE RF6052 interface used by the PHY and hardware layers. It is the small public contract for configuring RF bandwidth, transmit power, and radio-table initialization.

## Important APIs/Data Structures

The header defines `RF6052_MAX_TX_PWR` as `0x3F`, the per-byte maximum TX power index used by `rf.c`. It declares:

- `rtl88e_phy_rf6052_set_bandwidth()`
- `rtl88e_phy_rf6052_set_cck_txpower()`
- `rtl88e_phy_rf6052_set_ofdm_txpower()`
- `rtl88e_phy_rf6052_config()`

There are no structs in this header; callers pass `struct ieee80211_hw *`, channel/bandwidth values, and power-level arrays.

## Control Flow

The header has no runtime control flow. It enables compile-time linkage between the PHY/hardware code and the implementations in `rf.c`.

## Dependencies

The declarations require `struct ieee80211_hw`, `u8`, and `bool` to be defined by included kernel/driver headers before this file is used. The implementation depends on `reg.h`, `phy.h`, and `dm.h`, but the header intentionally keeps that dependency surface small.

## Integration Points

PHY code calls these functions when RF paths are initialized, channel bandwidth changes, and CCK/OFDM power values are applied. `rf.c` includes this header to keep definitions synchronized with declarations. The constant is also an integration constraint for callers that precompute TX power bytes.

## Risks

The API assumes caller-owned power arrays have at least the RF path entries that the implementation reads. There is no type-level distinction between CCK, OFDM, BW20, and BW40 power arrays, so argument order mistakes compile. The maximum TX power is a raw index, not a dBm value.

## Test/Build Signals

Compilation verifies that callers and `rf.c` agree on prototypes. Runtime validation comes indirectly through RF initialization, transmit power programming, bandwidth switching, and absence of unresolved-symbol or module-load failures.
