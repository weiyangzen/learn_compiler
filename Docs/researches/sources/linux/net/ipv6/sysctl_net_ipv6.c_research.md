# Research: sources/linux/net/ipv6/sysctl_net_ipv6.c

## Purpose

`sysctl_net_ipv6.c` registers IPv6 sysctl tables under `/proc/sys/net/ipv6`, plus per-namespace route and ICMP sysctl subtrees. It maps template entries from `init_net` storage to each network namespace and notifies route users when multipath hash settings change.

## Important APIs/Data Structures

- `ipv6_table_template[]` defines writable per-net IPv6 knobs such as `bindv6only`, flowlabel policy, nonlocal bind, extension-header limits, multipath hash policy/fields, Segment Routing flowlabel behavior, FIB notification behavior, and IOAM IDs.
- `ipv6_rotable[]` defines global read/write entries registered only in `init_net`, including MLD settings and optional CALIPSO cache controls.
- `proc_rt6_multipath_hash_policy()` and `proc_rt6_multipath_hash_fields()` wrap min/max sysctl handlers and emit `NETEVENT_IPV6_MPATH_HASH_UPDATE` on successful writes.
- `ipv6_sysctl_net_init()` duplicates the template, retargets data pointers to the current `struct net`, obtains route and ICMP sysctl tables, and registers all three per-net tables.
- `ipv6_sysctl_register()` and `ipv6_sysctl_unregister()` register the global table and pernet subsystem.

## Control Flow

Initialization first registers the global `ipv6_rotable` under `net/ipv6` in `init_net`. It then registers a pernet subsystem. For each namespace, `ipv6_sysctl_net_init()` duplicates `ipv6_table_template`, adjusts each `.data` pointer by the offset between the target `struct net` and `init_net`, allocates route and ICMP sysctl tables, then registers `net/ipv6`, `net/ipv6/route`, and `net/ipv6/icmp` tables. Error unwinding unregisters already registered tables and frees allocated table copies in reverse order.

Per-namespace exit obtains each table copy from the registered header's `ctl_table_arg`, unregisters ICMP, route, and IPv6 tables, then frees their memory. Writes to multipath hash policy and fields flow through custom handlers that call the standard min/max parser first and notify only when a write succeeds.

## Dependencies

The file depends on sysctl registration, network namespace pernet operations, IPv6 per-net sysctl storage, route and ICMP sysctl table providers, netevent notification, FIB multipath hash constants, IOAM defaults, MLD sysctl globals, and optional NetLabel/CALIPSO symbols.

## Integration Points

IPv6 stack initialization calls `ipv6_sysctl_register()` to expose sysctls after base IPv6 state exists. Routing code responds to `NETEVENT_IPV6_MPATH_HASH_UPDATE` when multipath hash knobs change. Route and ICMP modules provide table initialization and sizing helpers consumed here. Namespace teardown relies on these unregister paths to avoid stale proc entries.

## Risks

The pointer retargeting loop assumes every `.data` pointer in `ipv6_table_template` points inside `init_net`; adding static storage there would be corrupted by the offset adjustment. Error unwinding must keep allocation and registration order exact. Multipath notification must happen only after successful writes. Global `ipv6_rotable` entries are not per-net, so adding namespace-specific state there would leak behavior across namespaces.

## Test/Build Signals

Build with and without `CONFIG_NETLABEL`. Runtime signals include `/proc/sys/net/ipv6` entries appearing in new namespaces, route and ICMP subtrees registering and unregistering cleanly, min/max rejection for bounded fields, multipath hash writes triggering route hash update notifications, and namespace creation/destruction under memory-pressure fault injection.
