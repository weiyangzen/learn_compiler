# Research: sources/linux/net/tipc/addr.h

## Purpose
`addr.h` declares TIPC address utility APIs and inline helpers for local addressing, scopes, and internal socket address validation. It is the internal contract between TIPC sockets, name lookup, bearer setup, and node identity code.

## Important APIs/Data Structures
`struct tipc_uaddr` is the internal version of `struct sockaddr_tipc` and must remain aligned with that external layout. It stores family, address type, scope, and a union of service address, service range, and socket address forms. Inline helpers include `tipc_uaddr()`, `tipc_uaddr_valid()`, `tipc_own_addr()`, `tipc_own_id()`, `tipc_own_id_string()`, `tipc_cluster_mask()`, `tipc_node2scope()`, `tipc_scope2node()`, and `in_own_node()`.

Declared C APIs are `tipc_in_scope()`, `tipc_set_node_id()`, `tipc_set_node_addr()`, and `tipc_nodeid2string()`.

## Control Flow
Callers initialize an internal address with `tipc_uaddr()`, validate user-provided address data with `tipc_uaddr_valid()`, then convert between scope and node information using the inline helpers. Local identity helpers read the per-net `struct tipc_net`; `tipc_own_id()` returns `NULL` until a node ID string exists.

## Dependencies
The header depends on Linux types, public TIPC UAPI definitions, network namespace declarations, generic netns access, and `core.h` for `struct tipc_net`, `NODE_ID_LEN`, and inline net accessors.

## Integration Points
TIPC socket address parsing, service range registration, scope handling, bearer media setup, and node initialization all use this header. The implementation side is `addr.c`, while `core.h` supplies per-network namespace storage.

## Risks
The alignment requirement for `struct tipc_uaddr` is critical because it mirrors `struct sockaddr_tipc`. Validation only checks minimum length, family, address type, and service range ordering; deeper semantic validation is left to callers. `tipc_own_id()` depends on `strlen(node_id_string)`, so binary IDs that format to an empty string would be problematic, although normal setup avoids that state.

## Test/Build Signals
Useful signals include compile coverage for all users of `struct tipc_uaddr`, socket bind/connect tests for service address, service range, and socket address forms, invalid length/type rejection, scope conversion tests, and node identity initialization before media enablement.
