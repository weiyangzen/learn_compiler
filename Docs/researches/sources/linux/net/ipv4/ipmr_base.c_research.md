# Research: sources/linux/net/ipv4/ipmr_base.c

## Purpose
Provides common multicast routing support shared by IPv4 `ipmr` and IPv6 `ip6mr`. It handles generic VIF initialization, multicast routing table allocation/freeing, MFC hash lookups, procfs sequence traversal helpers, netlink route fill/dump helpers, and fib notifier dump support.

## Important APIs/Data Structures
Primary APIs are `vif_device_init`, `mr_table_alloc`, `mr_table_free`, `mr_mfc_find_parent`, `mr_mfc_find_any_parent`, `mr_mfc_find_any`, `mr_fill_mroute`, `mr_table_dump`, `mr_rtm_dumproute`, and `mr_dump`. Key data structures come from `linux/mroute_base.h`: `struct mr_table`, `struct mr_mfc`, `struct vif_device`, `struct mr_table_ops`, `struct mr_vif_iter`, and `struct mr_mfc_iter`.

## Control Flow
`mr_table_alloc` allocates a table, initializes an `rhltable`, cache lists, unresolved queue, RCU work item, expiration timer, and then calls the protocol-specific table setup callback. MFC lookup helpers query the hash table using protocol-provided compare arguments and parent VIF constraints. Procfs helpers iterate VIFs and resolved/unresolved cache entries. Route dump helpers fill rtnetlink `RTA_IIF`, `RTA_MULTIPATH`, `RTA_MFC_STATS`, and `RTA_EXPIRES`, then walk tables and cache lists while tracking netlink dump cursor state.

## Dependencies
Depends on `rhashtable`/`rhltable`, RCU workqueues, netlink attribute helpers, rtnetlink route message types, multicast base structs, seq_file support when procfs is enabled, and protocol callbacks supplied in `struct mr_table_ops`.

## Integration Points
IPv4 and IPv6 multicast routing implementations provide hash parameters, compare arguments, table iteration callbacks, fill callbacks, and expiration handlers. Fib notifier dumps call `mr_dump` to replay VIF and MFC add events to listeners. Rtnetlink route dumps call `mr_rtm_dumproute` and `mr_table_dump`.

## Risks
The helpers assume callers hold the right RCU, RTNL, or protocol lock context for list and device traversal. `mr_fill_mroute` must not dereference unresolved entries as if they had valid parent VIFs. Dump cursor accounting across resolved and unresolved lists is fragile: incorrect `cb->args` handling can duplicate or skip entries. Table freeing is deferred through RCU work, so callers must not reuse table memory after scheduling free.

## Test/Build Signals
Builds when multicast routing support selects the common base code. Runtime signals include successful route dumps for resolved and unresolved MFC entries, filtered dumps by output device, notifier dump replay, and clean namespace/table teardown after RCU grace periods.
