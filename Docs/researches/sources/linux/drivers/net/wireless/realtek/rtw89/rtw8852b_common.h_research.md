# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852b_common.h

## Purpose

`rtw8852b_common.h` defines the shared RTL8852B-family interface used by RTL8852B and related 8852Bx variants. It declares efuse layouts, PMAC/TSSI helper structures, the `rtw8852bx_info` function table, and inline wrappers that dispatch chip code to the common implementation.

## Important APIs and Data Structures

`RF_PATH_NUM_8852BX` and `BB_PATH_NUM_8852BX` define the shared two-path layout. `enum rtw8852bx_pmac_mode` describes PMAC test modes: no test, packet TX, packet RX, and continuous TX.

`struct rtw8852bx_efuse` is a packed logical efuse map. It contains TSSI offsets for paths A/B, channel plan, crystal trim, calibration flags, RFE and coexistence fields, country code, thermal values, RX gain offsets, power-index/difference fields, and a union for USB-style and external/PCIe-style MAC-address placement.

`struct rtw8852bx_tssi_offset` stores CCK, 2 GHz MCS, and 5 GHz MCS TSSI offsets. `struct rtw8852bx_bb_pmac_info` describes PMAC TX control fields. `struct rtw8852bx_bb_tssi_bak` stores BB/RF state saved around TSSI calibration.

`struct rtw8852bx_info` is the central function-pointer table. It exposes MAC BB/RF enable/disable, BB reset/setup/path control, PMAC packet TX, TSSI backup/restore, channel MAC/BB programming, BTG/NBTG controls, PPDU/RSSI conversion, efuse/phycap parsing, power trim, TX power programming, thermal readout, ADC config, and BTC helper operations.

Inline wrappers such as `rtw8852bx_set_channel_bb()`, `rtw8852bx_set_txpwr()`, `rtw8852bx_btc_init_cfg()`, and `rtw8852bx_mac_enable_bb_rf()` dispatch through the global `rtw8852bx_info` table.

## Control Flow

The header implements lightweight dispatch flow only. Chip-specific code calls inline `rtw8852bx_*` wrappers, which call the corresponding function pointer in `rtw8852bx_info`. The actual behavior is implemented in `rtw8852b_common.c`.

This creates a two-layer flow: RTL8852B chip ops call common wrappers, and common wrappers call the implementation table. That keeps the public symbol surface stable while allowing the common implementation to be grouped in one exported object.

## Dependencies

The only local include is `core.h`, which supplies core driver, channel, PHY, RX PPDU, efuse, and coexistence types. The packed efuse map depends on TSSI group constants from core-level headers.

The inline wrappers depend on a valid exported `rtw8852bx_info` object at link and runtime.

## Integration Points

The header integrates `rtw8852b.c` with `rtw8852b_common.c`: chip ops reference wrapper names, while the common C file fills the function table with concrete implementations.

The efuse structures integrate raw logical efuse maps with common parser code. The BB/TSSI backup structure integrates RFK TSSI calibration in `rtw8852b_rfk.c` with common BB path and PMAC helpers.

BTC wrappers integrate chip ops with coexistence controls for WL priority, BT RSSI conversion, BT counters, S1 standby, and WL RX gain.

## Risks

Most inline wrappers do not null-check function pointers. An incomplete `rtw8852bx_info` initializer would compile but crash when the wrapper is called.

`struct rtw8852bx_efuse` is packed and offset-sensitive. Any field movement or size change must match the hardware/logical efuse map exactly. The unionized MAC address location is HCI-dependent, so parser code must keep PCIe and USB paths distinct.

The global table design is not per-device. It assumes all users of this common family share one implementation table; variant-specific exceptions must be handled inside the implementation functions.

## Test and Build Signals

Build signals include successful compilation of users of all inline wrappers and successful link against `rtw8852bx_info`. Warnings about packed bitfields or incompatible pointer types are high-value signals.

Runtime signals include efuse MAC address parsing for both PCIe and USB, channel MAC/BB setup across 2.4/5 GHz and 20/40/80 MHz, TX power setup, thermal reads, TSSI backup/restore during RFK, and BTC state changes through the common wrappers.
