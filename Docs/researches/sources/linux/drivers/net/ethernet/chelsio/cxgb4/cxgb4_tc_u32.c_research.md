# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/cxgb4_tc_u32.c

## Purpose
This file implements legacy TC u32 classifier offload for cxgb4. It parses u32 knodes into Chelsio filter specifications, supports linked buckets for L4 header matching, installs filters, and deletes filters/link-associated state.

## Important APIs/Data Structures
- `cxgb4_config_knode()` validates and programs a u32 knode.
- `cxgb4_delete_knode()` locates and deletes filters or linked-bucket filters associated with a knode handle.
- `fill_match_fields()` maps selected u32 keys to parser-table callbacks from `cxgb4_tc_u32_parse.h`.
- `fill_action_fields()` supports one action: drop or egress redirect to another port on the same adapter.
- `cxgb4_init_tc_u32()` allocates the jump/link table and per-link TID bitmaps.
- `cxgb4_cleanup_tc_u32()` frees all u32 table memory.

## Control Flow
Config first checks that hardware TC and the u32 table are enabled, accepts only IPv4/IPv6 protocols, reserves a free LETCAM filter id by priority, and validates root or linked u32 handles. If the knode contains a link handle, it searches the supported next-header jump templates, translates current header keys into a saved partial filter spec, records the jump parser for that linked bucket, and returns without installing a hardware filter.

For a terminal knode, config copies any saved linked spec, parses linked-header keys when needed, parses base IPv4/IPv6 keys, translates the single supported action, sets ingress port, hit counts, and IP type, then calls `cxgb4_set_filter()`. Delete scans high-priority and normal filter tables by TC cookie, removes the matching hardware filter, clears link bitmaps, and if deleting a link source, removes all filters associated with that link.

## Dependencies
The file depends on TC gact and mirred action helpers, `cxgb4.h`, `cxgb4_filter.h`, `cxgb4_tc_u32_parse.h`, and `cxgb4_tc_u32.h`. It uses adapter TID/filter tables and bitmaps.

## Integration Points
It is dispatched by cxgb4 TC setup for u32 classifier operations. It integrates with the common filter allocator/deleter and shares TC priority handling with other filter offloads.

## Risks
Supported u32 syntax is narrow: only known offsets, IPv4/IPv6 fields, TCP/UDP L4 port jumps, and one action are allowed. Some early validation failures happen after reserving a filter id candidate but before programming; the candidate is not allocated until set-filter, but callers may see generic `-EINVAL`. Delete scans filter tables manually and must account for IPv6 multi-slot filters correctly.

## Test/Build Signals
Signals include successful offload of root IPv4/IPv6 drop and redirect rules, linked TCP/UDP port rules, rejection of unsupported offsets/actions, deletion of terminal and linked knodes, and no stale TID bits in linked bucket maps after cleanup.
