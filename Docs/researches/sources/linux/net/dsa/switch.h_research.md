# Research: sources/linux/net/dsa/switch.h

## Purpose
This header defines the internal DSA notifier event contract and associated payload structures used to coordinate switch-tree operations.

## Important APIs and Data Structures
The anonymous enum lists `DSA_NOTIFIER_*` events for ageing time, bridge join/leave, FDB/MDB/VLAN add/delete, host variants, LAG and LAG FDB events, MTU, tag protocol changes, tag_8021q VLANs, and conduit state changes. Payload structures include `dsa_notifier_bridge_info`, `dsa_notifier_fdb_info`, `dsa_notifier_lag_info`, `dsa_notifier_vlan_info`, `dsa_notifier_tag_proto_info`, and others.

It also declares `dsa_vlan_find()`, `dsa_tree_notify()`, `dsa_broadcast()`, and switch notifier registration helpers.

## Control Flow
No executable control flow is present. The enum values and payload shapes define how event producers in `port.c`/`dsa.c` communicate with switch dispatch in `switch.c`.

## Dependencies
The header depends on `<net/dsa.h>` and forward-declared netlink/extack-related structures.

## Integration Points
`port.c` populates these payloads for runtime events. `switch.c` consumes them in `dsa_switch_event()`. `dsa.c` emits tag protocol and conduit state events during tree operations.

## Risks
Enum ordering is internal but must remain consistent across producers and consumers. Payload ownership matters: most structures carry pointers to caller-owned objects, so notifications must be synchronous and not retain pointers beyond the call.

## Test and Build Signals
Compilation validates producer/consumer agreement. Runtime signals include successful notifier dispatch for all supported DSA switchdev operations.
