# Research: sources/linux/drivers/staging/rtl8723bs/hal/HalBtcOutSrc.h

## Purpose
Defines the chip-independent Bluetooth coexistence abstraction used by RTL8723BS HAL coexistence code. It centralizes constants, query/set operation IDs, board/BT/link/statistics structures, callback typedefs, and exported wrapper functions that bridge chip-specific coexistence policy to the main Wi-Fi driver.

## Important APIs and Data Structures
`struct btc_board_info` records antenna count, BT-DM antenna count/position, and selected single antenna path. `struct btc_bt_info`, `struct btc_stack_info`, `struct btc_bt_link_info`, and `struct btc_statistics` hold driver-visible coexistence status and counters. `struct btc_coexist` is the main context: it stores bind/manual/init flags, adapter pointer, board/BT/link/statistics data, chip interface, power-mode bytes, and callback pointers for register access, BB/RF access, H2C, BT register access, and generic get/set operations. Enums define `BTC_GET_*`, `BTC_SET_*`, IPS/LPS/scan/associate/media/packet states, RSSI states, Wi-Fi bandwidth/traffic, and BT register classes.

## Control Flow
This header has no executable control flow. It defines the dispatch vocabulary used by `hal_btcoex.c` and chip-specific files. Runtime code passes `struct btc_coexist *` to policy functions, and those functions call the function pointers and get/set IDs declared here.

## Dependencies
The file depends on driver definitions for `SINGLEMAC_SINGLEPHY`, `DUALMAC_DUALPHY`, `DUALMAC_SINGLEPHY`, `BTC_ANTENNA_AT_*`, integer types, and `BIT*` macros through included precompiled headers. It assumes the concrete callback implementations are supplied by `hal_btcoex.c`.

## Integration Points
`hal_btcoex.c` initializes the global `GLBtCoexist` context using this layout and assigns callbacks. `HalBtc8723b1Ant.c` and `HalBtc8723b2Ant.c` consume the enums and callbacks to query Wi-Fi state and program coexistence behavior. Public `EXhalbtcoutsrc_*` prototypes expose the wrapper's notify API to other HAL/driver modules.

## Risks
The generic get/set interface is type-erased through `void *`, so callers and implementations must agree on the pointed-to type for every enum. Some set/get actions may be unsupported on this driver variant, so policy code must tolerate false returns. The broad singleton context design can be fragile for multi-adapter or rebind scenarios.

## Test and Build Signals
Build signals include compatible callback signatures across the wrapper and policy files. Runtime signals are successful binding of all callbacks in `hal_btcoex_Initialize`, sane board antenna values before dispatch, and expected changes in `btc_statistics` counters as Wi-Fi/BT events occur.
