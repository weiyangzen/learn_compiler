# Research: sources/linux/net/rds/bind.c

## Purpose
Maintains the global RDS bound-socket table and implements AF_RDS bind validation. It maps local IPv4/IPv6 address, port, and scope id to `struct rds_sock` for receive delivery.

## Important APIs/Data Structures
- `bind_hash_table` is an rhashtable keyed by `rs_bound_key`.
- `__rds_create_bind_key()` encodes address, network-order port, and scope id.
- `rds_find_bound()` looks up a live bound socket and takes a sock reference.
- `rds_add_bound()` inserts a socket, assigning an ephemeral port when requested.
- `rds_remove_bound()` removes a socket from the table and drops the bind reference.
- `rds_bind_lock_init()` and `rds_bind_lock_destroy()` manage the table lifecycle.

## Control Flow
`rds_bind()` validates sockaddr length/family and rejects invalid any, broadcast, multicast, or non-unicast addresses. IPv4 addresses are converted to IPv4-mapped IPv6. IPv6 link-local binds require a scope id. With the socket lock held, it rejects rebinding, validates scope compatibility with any connected address, chooses or verifies a transport, marks the socket `SOCK_RCU_FREE`, and inserts it in the rhashtable.

If the caller did not preselect a transport, bind asks for the preferred transport for the local address/scope. If the caller did preselect one, the transport's `laddr_check()` must accept the address. `rds_add_bound()` either uses the requested port or probes random ephemeral ports, excluding zero and `RDS_FLAG_PROBE_PORT`.

## Dependencies
Depends on rhashtable, IPv4/IPv6 helpers, socket locking/refcounts, RDS transport lookup/check callbacks, and `struct rds_sock` fields from `rds.h`.

## Integration Points
Receive paths use `rds_find_bound()` to deliver incoming messages. `af_rds.c` calls `rds_bind()` from proto ops and `rds_remove_bound()` during release. Transport modules influence bind acceptance through `laddr_check()`.

## Risks
The lookup path races with release, so it must honor `SOCK_DEAD` and only take nonzero references. Bind insertion takes an extra socket reference that must be released by remove. Ephemeral port search can fail with `-EADDRINUSE` if the table is saturated. Scope-id rules must remain consistent with connect handling.

## Test/Build Signals
Build requires rhashtable and RDS core. Runtime signals include IPv4 and IPv6 bind success, invalid address rejection, link-local scope requirement, explicit port conflict, ephemeral allocation, transport preselection rejection, receive lookup refcount behavior during close, and bind table init/destroy.
