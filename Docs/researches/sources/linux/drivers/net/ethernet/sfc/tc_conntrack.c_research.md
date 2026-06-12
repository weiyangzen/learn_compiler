# Research: sources/linux/drivers/net/ethernet/sfc/tc_conntrack.c

## Purpose
This file implements TC conntrack offload state for the SFC MAE hardware path. It tracks conntrack zones and entries, parses flow-table flower rules into hardware conntrack tuples, allocates CT counters, and installs/removes entries through MAE firmware helpers.

## Important APIs/Data Structures
Two rhashtables hold `struct efx_tc_ct_zone` keyed by zone and `struct efx_tc_ct_entry` keyed by fields up to `linkage`, including cookie, L3/L4 tuple, NAT fields, mark, counter, and zone pointer. Public APIs are `efx_tc_init_conntrack()`, `efx_tc_destroy_conntrack()`, `efx_tc_fini_conntrack()`, `efx_tc_ct_register_zone()`, and `efx_tc_ct_unregister_zone()`.

## Control Flow
Initialization creates zone and entry rhashtables. Zone registration inserts or references a zone and registers `efx_tc_flow_block()` with `nf_flow_table_offload_add_cb()`. Flow replace allocates a CT entry, inserts it into the table, parses exact IPv4/IPv6 TCP/UDP matches, parses CT metadata and IPv4 NAT mangles, allocates a CT counter, and calls `efx_mae_insert_ct()`. Destroy removes the entry from the zone list, calls `efx_mae_remove_ct()`, removes it from the rhashtable, waits for RCU, releases its counter, and frees it. Stats reports only last-use time from the CT counter.

## Dependencies
The file depends on `tc_conntrack.h`, `tc.h`, `mae.h`, Linux flow dissector/action APIs, nf_flow_table callback APIs, rhashtable, RCU, mutexes, and TC counter allocation from `tc_counters.c`.

## Integration Points
Hardware integration is through `efx_mae_insert_ct()` and `efx_mae_remove_ct()`. TC integration is through `TC_SETUP_CLSFLOWER` callbacks from netfilter flowtable offload. Counter integration uses `EFX_TC_COUNTER_TYPE_CT` and `efx_tc_flower_allocate_counter()`.

## Risks
The parser requires exact IPv4/IPv6 addresses, TCP/UDP ports, and protocol masks; unsupported keys or labels return `-EOPNOTSUPP`. NAT is IPv4-only and mixed SNAT/DNAT mangles are rejected. Lifetime is delicate: stats can race with removal, so removal delays freeing until after an RCU grace period. Teardown warns if zones or entries remain.

## Test/Build Signals
Build signals include availability of netfilter flowtable offload types and MAE symbols. Runtime signals include debug logs for duplicate CT cookies, zone reuse, insert/remove failures, and unsupported match/action details. Functional tests should exercise zone refcounting, replace/destroy/stats, IPv4/IPv6 tuple parsing, NAT rejection cases, and teardown cleanup.
