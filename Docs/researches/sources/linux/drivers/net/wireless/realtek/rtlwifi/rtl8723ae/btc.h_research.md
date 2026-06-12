# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/btc.h

## Purpose
This small header provides RTL8723AE Bluetooth coexistence C2H bookkeeping definitions and includes the broader coexistence interface.

## Important APIs/Data Structures
- `struct bt_coexist_c2h_info` tracks whether C2H events should be parsed and whether a C2H event is present through `no_parse_c2h` and `has_c2h` flags.
- It includes `../wifi.h` for rtlwifi base types and `hal_bt_coexist.h` for coexistence state constants and APIs.

## Control Flow
The header has no runtime control flow. It contributes a data structure used by code that handles firmware-to-host coexistence events.

## Dependencies
It depends on local RTL8723AE coexistence definitions and rtlwifi base type declarations.

## Integration Points
`hal_btc.h` includes this header and exposes C2H event handling with `rtl_8723e_c2h_command_handle`. It is part of the boundary between firmware C2H messages and host-side coexistence state.

## Risks
The two fields are byte-sized flags with no enforced semantics, so producers and consumers must agree on when parsing is suppressed and when pending C2H data exists. Because this header pulls in `hal_bt_coexist.h`, include-order changes can increase coupling.

## Test/Build Signals
Compile success confirms the structure and includes are consistent. Runtime signals are correct parsing or intentional suppression of Bluetooth coexistence C2H events.
