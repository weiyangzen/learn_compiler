# Research: sources/linux/include/net/rsi_91x.h

## Purpose
Declares shared constants and callbacks for Redpine/RSI 91x coexistence queues, host interfaces, and module operations.

## Important APIs/Data Structures
Queue ID macros, `enum rsi_coex_queues`, `enum rsi_host_intf`, `struct rsi_proto_ops`, `struct rsi_mod_ops`, and `rsi_bt_ops`.

Source inventory: 2 structs, 3 enums, 0 callback typedefs, 7 macros, and 1 function declarations or inline helpers. Representative structs: `rsi_proto_ops`, `rsi_mod_ops`. Representative enums: `rsi_coex_queues`, `rsi_host_intf`. Representative macros: `RSI_COEX_Q`, `RSI_BT_Q`, `RSI_WLAN_Q`, `RSI_WIFI_MGMT_Q`, `RSI_WIFI_DATA_Q`, `RSI_BT_MGMT_Q`, `RSI_BT_DATA_Q`. Representative functions/helpers: `rsi_host_intf`.

## Control Flow
RSI modules describe attach/detach and packet-receive callbacks; drivers classify traffic into coexistence queues and host-interface types before invoking protocol operations.

## Dependencies
The header includes `<linux/skbuff.h>`. Its include guard is `__RSI_HEADER_H__`. No major conditional compilation branch is visible in this header.

## Integration Points
Shared by RSI WLAN/Bluetooth coexistence code and bus-specific host-interface drivers.

## Risks
Queue IDs are firmware-facing. Misclassifying traffic or omitting detach paths can break WLAN/BT coexistence or leak module state.

## Test/Build Signals
Useful signals are successful compilation of translation units that include `sources/linux/include/net/rsi_91x.h`, sparse or compiler warnings around the inline helpers and packed structures, and subsystem-specific build coverage for any config-gated branches. For ABI-style headers, additional confidence comes from netlink, packet-format, or driver tests that exercise the declared constants and structures without changing their numeric values or layout.
