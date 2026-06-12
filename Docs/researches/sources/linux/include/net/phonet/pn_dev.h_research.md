# Research: sources/linux/include/net/phonet/pn_dev.h

## Purpose
Declares Phonet per-net device/address/route management structures and APIs.

## Important APIs/Data Structures
`struct phonet_device_list`, `struct phonet_device`, `phonet_device_init`, netlink register, address add/delete/get/lookup, route add/delete/output, RCU route lookup, and seq operations.

Source inventory: 6 structs, 0 enums, 0 callback typedefs, 1 macros, and 15 function declarations or inline helpers. Representative structs: `net`, `phonet_device_list`, `list_head`, `phonet_device`, `net_device`, `rcu_head`. Representative enums: none found in this header. Representative macros: `PN_NO_ADDR`. Representative functions/helpers: `phonet_device_list`, `phonet_device_init`, `phonet_device_exit`, `phonet_netlink_register`, `phonet_device_get`, `phonet_address_add`, `phonet_address_del`, `phonet_address_get`, `phonet_address_lookup`, `phonet_address_notify`, plus 5 more.

## Control Flow
Per-network namespace state tracks Phonet devices and routes; address and route changes notify netlink listeners, while output paths look up an egress net_device for a destination address.

## Dependencies
The header includes `<linux/list.h>`, `<linux/spinlock.h>`. Its include guard is `PN_DEV_H`. No major conditional compilation branch is visible in this header.

## Integration Points
Connects Phonet sockets and protocol send paths to netdevice addresses, routes, proc/seq listings, and Phonet netlink notifications.

## Risks
Route lookup has RCU variants and non-RCU output variants; callers must use the right lifetime rules for returned net_device pointers.

## Test/Build Signals
Useful signals are successful compilation of translation units that include `sources/linux/include/net/phonet/pn_dev.h`, sparse or compiler warnings around the inline helpers and packed structures, and subsystem-specific build coverage for any config-gated branches. For ABI-style headers, additional confidence comes from netlink, packet-format, or driver tests that exercise the declared constants and structures without changing their numeric values or layout.
