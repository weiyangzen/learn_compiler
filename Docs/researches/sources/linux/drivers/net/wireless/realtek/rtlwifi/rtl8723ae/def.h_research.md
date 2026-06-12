# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/def.h

## Purpose
This header defines RTL8723AE chip identity bits, RF/power enums, descriptor queue/rate ids, and small hardware-status structures used across the chip driver.

## Important APIs/Data Structures
- Chip-version masks and helpers (`GET_CVID_*`, `IS_8723_SERIES`, `IS_1T1R`, `IS_VENDOR_8723_A_CUT`, etc.) decode `rtlhal->version`.
- Enums define RF operation, RF power states, power-save modes, PCI interface selection, descriptor queue selection, and hardware descriptor rate ids.
- `struct phy_sts_cck_8723e_t` models CCK PHY status bytes, and `struct h2c_cmd_8723e` describes an H2C command payload.

## Control Flow
There is no function control flow. The macros expand inside hardware, PHY, TRX, firmware, and coexistence code to choose chip-revision behavior and descriptor values.

## Dependencies
It depends on the kernel `BIT` macro and base integer types provided through including rtlwifi/Linux headers.

## Integration Points
Descriptor queue/rate definitions are consumed by TX/RX code. Chip revision helpers are used by Bluetooth coexistence and PHY/RF code to branch around A-cut/B-cut differences. RF and power enums align local code with rtlwifi/mac80211 state.

## Risks
Version masks and rate ids are low-level ABI values. A wrong bit definition causes feature detection or descriptor programming to select the wrong hardware path. The `BT_STATE_MAX` value appears lower than the last enum entry name, so range checks using it require care.

## Test/Build Signals
Build success validates macro availability. Runtime signals include correct chip revision logs/branches, valid queue/rate behavior, and no unexpected coexistence/PHY behavior on specific RTL8723AE cuts.
