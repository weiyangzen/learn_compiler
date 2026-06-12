# Research: sources/linux/include/net/ioam6.h

## Purpose
Defines IPv6 In-situ OAM namespace/schema state and APIs for trace data filling, netns storage, initialization, tunnel integration, and Generic Netlink events.

## Important APIs/Data Structures
`struct ioam6_namespace` stores rhashtable node, RCU head, optional schema pointer, namespace ID, and narrow/wide data fields. `struct ioam6_schema` stores rhashtable node, RCU head, namespace pointer, schema ID, length, header, and flexible data. `struct ioam6_pernet_data` holds a mutex and namespace/schema rhashtables. `ioam6_pernet()` retrieves per-net IPv6 IOAM state when IPv6 is enabled.

## Control Flow
Initialization sets up core IOAM and tunnel support. Runtime code looks up namespaces by ID, computes trace node length from trace type, fills trace data into skbs for input or output, and emits IOAM events with netlink payloads. Exit functions tear down core and tunnel state.

## Dependencies
Depends on net namespaces, IPv6, IOAM UAPI and Generic Netlink UAPI definitions, rhashtable types, mutexes, RCU, and skbs.

## Integration Points
Used by IPv6 IOAM option processing, lightweight tunnel support, per-netns IOAM configuration, and IOAM Generic Netlink notifications.

## Risks
`ioam6_pernet()` returns NULL without IPv6 support, so callers must guard config paths. Namespace/schema pointers are RCU-managed and protected by a per-net mutex for updates. Trace length computation must match the trace type bits expected by packet option layout.

## Test/Build Signals
Signals include IPv6-enabled and disabled builds, namespace/schema add/delete lookup, trace data insertion on input/output, tunnel init/exit, and IOAM netlink event delivery.
