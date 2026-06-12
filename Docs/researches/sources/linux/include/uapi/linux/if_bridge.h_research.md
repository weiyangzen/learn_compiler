# Research: sources/linux/include/uapi/linux/if_bridge.h

## Purpose
This header defines the Linux bridge UAPI for legacy bridge ioctls, sysfs names, bridge states, VLAN attributes, MRP, CFM, MST, VLAN database, multicast database, router attributes, xstats, boolean options, and querier state.

## Important APIs and Data Structures
Legacy structs include `__bridge_info`, `__port_info`, and `__fdb_entry`. VLAN and stats records include `bridge_vlan_info`, `bridge_vlan_xstats`, `bridge_stp_xstats`, and `br_vlan_msg`. MRP/CFM/MST structs and enums define nested netlink attributes. MDB support uses `br_port_msg`, `br_mdb_entry`, `br_mcast_stats`, and many `MDBA_*`/`MDBE_*` enums. `br_boolopt_id` and `br_boolopt_multi` encode boolean bridge options.

## Control Flow
Legacy bridge tools can use BRCTL commands and fixed structs. Modern tooling sends rtnetlink messages with nested bridge attributes for VLAN, MRP, CFM, MST, MDB, router, stats, boolean-option, or querier operations; the kernel replies using the same attribute families.

## Dependencies
It includes `<linux/types.h>`, `<linux/if_ether.h>`, and `<linux/in6.h>`.

## Integration Points
The header integrates with the bridge driver, switchdev/offload reporting, iproute2 bridge tooling, multicast snooping, VLAN filtering, MRP ring support, CFM, and MST configuration.

## Risks
This is a large nested netlink ABI. Attribute-family context matters, so a numeric value is meaningful only under the right parent. Parsers must tolerate unknown attributes, validate lengths, and preserve legacy struct layouts.

## Test and Build Signals
Build signals include bridge tooling and kernel UAPI checks. Runtime signals include bridge creation/control, VLAN add/delete/dump, FDB/MDB dumps, multicast/router state, MRP/CFM/MST configuration where supported, and xstats with expected counters.
