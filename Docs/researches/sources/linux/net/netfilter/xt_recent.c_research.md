# Research: sources/linux/net/netfilter/xt_recent.c

## Purpose
`xt_recent.c` implements the `recent` match, maintaining named per-netns tables of recently seen IPv4/IPv6 addresses with timestamp histories.

## Important APIs/data structures
Key structures are `struct recent_entry`, `struct recent_table`, and `struct recent_net`. Module parameters control list totals, hash size, proc permissions, UID, and GID. Core helpers include `recent_entry_lookup()`, `recent_entry_init()`, `recent_entry_update()`, `recent_entry_reap()`, `recent_table_lookup()`, and `recent_mt()`.

## Control flow
Rule insertion validates flags, operation exclusivity, hit-count limits, proc names, and timestamp-ring sizing, then creates or references a named table. Packet matching selects source or destination address, applies masks and optional TTL matching, and under `recent_lock` performs set, remove, check, update, and reap behavior. Proc writes can flush, add, or remove entries. Per-net init and exit create and remove `/proc/net/xt_recent`.

## Dependencies
Dependencies include x_tables, procfs/seq_file, pernet operations, jhash/random seed initialization, IPv4/IPv6 parsing, skbuff headers, spinlocks, mutexes, and vmalloc-capable allocation.

## Integration points
Aliases `ipt_recent` and `ip6t_recent` expose the match. The proc interface is an operational integration point for inspection and manual table edits.

## Risks
Packet path and procfs writes mutate shared state, making lock ordering and refcounts important. Timestamp-ring resizing flushes table entries. Large hit-count or list settings increase memory use.

## Test/build signals
Build requires xtables and procfs for manual table control. Tests should cover revisions 0/1, set/remove/check/update, TTL matching, masks, hit counts and seconds windows, reap behavior, proc add/remove/flush, IPv4/IPv6 entries, table reuse/refcounts, and namespace teardown.
