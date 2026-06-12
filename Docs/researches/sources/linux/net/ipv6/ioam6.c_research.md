# Research: sources/linux/net/ipv6/ioam6.c

## Purpose
`ioam6.c` implements IPv6 In-situ OAM namespace and schema management plus trace-data filling. It provides a generic-netlink control plane for IOAM namespaces/schemas, stores per-net IOAM state in rhashtables, emits IOAM events, and fills preallocated trace option data during packet processing.

## Important APIs/Data Structures
Per-net state is `struct ioam6_pernet_data`, containing namespace and schema rhashtables plus a mutex. `struct ioam6_namespace` stores namespace id, 32-bit and wide data, and an optional attached schema. `struct ioam6_schema` stores schema id, header, aligned data length, payload, and an optional back-reference to the namespace.

Generic-netlink operations include namespace add/delete/dump, schema add/delete/dump, and namespace-schema binding. Runtime APIs include `ioam6_namespace()`, `ioam6_trace_compute_nodelen()`, `ioam6_fill_trace_data()`, `ioam6_event()`, `ioam6_init()`, and `ioam6_exit()`.

## Control Flow
Namespace and schema add paths validate required attributes, lock the per-net mutex, check duplicate ids in the relevant rhashtable, allocate objects, initialize encoded fields, and insert. Delete paths remove objects from the rhashtable and clear any reciprocal namespace/schema pointer before RCU freeing.

Dump paths allocate an rhashtable iterator in netlink callback state, walk entries, and encode multipart generic-netlink replies. `ioam6_genl_ns_set_schema()` attaches, replaces, or detaches schemas while preserving one-to-one namespace/schema relationships.

Trace filling starts at `ioam6_fill_trace_data()`, which skips overflowed traces, computes schema space for bit 22, checks remaining trace space, and delegates field emission to `__ioam6_fill_trace_data()`. The fill routine writes hop-limit/node-id, interface ids, timestamps, namespace data, queue depth, wide fields, unavailable placeholders for unsupported fields, and optional schema snapshot data.

## Dependencies
The file depends on generic netlink, rhashtable, RCU, network namespace lifecycle, IPv6 device configuration, skb timestamps, queue discipline statistics, and IOAM UAPI constants in `linux/ioam6.h` and `linux/ioam6_genl.h`.

## Integration Points
The optional IOAM lightweight tunnel module calls `ioam6_iptunnel_init()` and uses `ioam6_namespace()`/`ioam6_fill_trace_data()` to populate packet trace options. Generic-netlink users configure namespaces and schemas. `ioam6_event()` multicasts trace events to the IOAM event group.

## Risks
Namespace/schema back-references are updated under a mutex but read through RCU, so lifetime and pointer clearing order are important. Trace writes depend on correct `remlen`, `nodelen`, and schema length arithmetic; mistakes can corrupt Hop-by-Hop option data. Queue-depth reads lock qdisc state in packet context and must keep locking bounded.

## Test/Build Signals
Build signals include IPv6 IOAM and optional `CONFIG_IPV6_IOAM6_LWTUNNEL`. Runtime signals include adding/dumping/deleting namespaces and schemas, schema reassignment, multicast event delivery, and packets receiving correct IOAM trace data with overflow set when space is insufficient.
