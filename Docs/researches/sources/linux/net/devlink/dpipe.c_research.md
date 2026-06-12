# Research: sources/linux/net/devlink/dpipe.c

## Purpose
`dpipe.c` implements devlink DPIPE table/header reporting, table entry dumping, counter enable control, and driver-facing registration helpers for hardware pipeline introspection.

## Important APIs/Data Structures
The file defines global Ethernet, IPv4, and IPv6 DPIPE headers with fields for destination MAC and destination IP. It serializes `struct devlink_dpipe_match`, `struct devlink_dpipe_action`, `struct devlink_dpipe_value`, `struct devlink_dpipe_entry`, `struct devlink_dpipe_header`, and `struct devlink_dpipe_table`.

Exported helpers include `devlink_dpipe_match_put()`, `devlink_dpipe_action_put()`, `devlink_dpipe_entry_ctx_prepare()`, `devlink_dpipe_entry_ctx_append()`, `devlink_dpipe_entry_ctx_close()`, `devlink_dpipe_entry_clear()`, `devl_dpipe_headers_register()`, `devl_dpipe_headers_unregister()`, `devlink_dpipe_table_counter_enabled()`, `devl_dpipe_table_register()`, `devl_dpipe_table_unregister()`, and `devl_dpipe_table_resource_set()`.

Netlink handlers include table get, entries get, headers get, and table counter set commands.

## Control Flow
Table get serializes each registered table with name, size, counter state, optional resource binding, matches, and actions. It sends multipart replies and restarts with a new skb when space runs out. Entry get looks up a named table, asks the driver's `entries_dump()` callback to append entries through the dump context helpers, then sends `NLMSG_DONE`.

Header get serializes the registered header set and each header's fields, also splitting multipart replies on skb size pressure. Counter set locates a table, rejects externally controlled counters, updates state, and calls `counters_set_update()` when present. Registration helpers add/remove RCU-protected table nodes under the devlink lock and attach optional resource metadata.

## Dependencies
The file depends on devlink internal netlink helpers, generic netlink skb construction, RCU list traversal, driver-provided `devlink_dpipe_table_ops`, and public devlink DPIPE structs/enums.

## Integration Points
Drivers register supported DPIPE headers and tables through the exported `devl_*` APIs, implement callbacks to dump table shape and entries, and query `devlink_dpipe_table_counter_enabled()` before allocating per-entry counters. Userspace consumes the data through devlink DPIPE generic netlink commands.

## Risks
DPIPE dumping is sensitive to skb size and multipart restart logic; failing to advance state can loop or truncate output. Driver callbacks must produce values consistent with declared matches/actions and must free per-entry allocations through `devlink_dpipe_entry_clear()`. RCU table unregister means readers can still see tables briefly after removal. This source copy includes duplicated-looking lines around some error checks, so compile validation matters.

## Test/Build Signals
Tests should cover table/header get with large outputs, named table filtering, entry dump error paths, counter enable/disable with external-control rejection, table duplicate registration, unregister during reads, and memory cleanup of entry value/mask buffers.
