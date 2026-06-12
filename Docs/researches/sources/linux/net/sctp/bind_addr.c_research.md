# Research: sources/linux/net/sctp/bind_addr.c

## Purpose
`bind_addr.c` manages SCTP bind-address collections for endpoints and associations. It copies, duplicates, adds, removes, serializes, parses, matches, checks conflicts, and scopes local transport addresses.

## Important APIs/Data Structures
The central structure is `struct sctp_bind_addr`, which owns a port and an RCU-protected `address_list` of `struct sctp_sockaddr_entry`. Each entry stores a `union sctp_addr`, state, validity flag, list node, and RCU head.

Important APIs include `sctp_bind_addr_init()`, `sctp_bind_addr_copy()`, `sctp_bind_addr_dup()`, `sctp_bind_addr_free()`, `sctp_add_bind_addr()`, `sctp_del_bind_addr()`, `sctp_bind_addrs_to_raw()`, `sctp_raw_to_bind_addrs()`, `sctp_bind_addr_match()`, `sctp_bind_addrs_check()`, `sctp_bind_addr_conflict()`, `sctp_bind_addr_state()`, `sctp_find_unmatch_addr()`, `sctp_is_any()`, `sctp_in_scope()`, `sctp_is_ep_boundall()`, and `sctp_scope()`.

## Control Flow
Initialization sets up an empty list and shared port. Add allocates a sockaddr entry, copies the address, fills the port if missing, marks it valid, and appends it under RCU assumptions that the socket lock protects writers. Delete finds an exact address, marks it invalid, removes it with RCU list deletion, and frees via `kfree_rcu()`.

Copying filters source addresses through `sctp_copy_one_addr()` according to requested scope and address-family flags. If global scope yields no address, it retries link scope for NAT-like cases; if still empty, it returns `-ENETUNREACH` and cleans the destination. Raw serialization omits address parameters when there is only one address, while raw parsing converts SCTP address parameters into socket addresses, avoids duplicates via `sctp_bind_addr_state()`, and cleans partial results on error.

Matching and conflict checks iterate valid addresses under RCU and use SCTP address-family comparison callbacks. Scope checks route through `sctp_scope()` plus the network namespace SCTP `scope_policy`.

## Dependencies
The file depends on SCTP address-family abstraction (`struct sctp_af`), endpoint/socket structures, global local address copying, RCU lists, network namespace SCTP policy, and IPv4/IPv6 address conversion helpers. It includes `<net/sctp/sctp.h>`, `<net/sctp/sm.h>`, socket, IPv6, and inet6 headers.

## Integration Points
Endpoint and association lifecycle code initializes and frees bind-address lists. Association setup copies endpoint addresses or cookie-provided addresses through this API. Chunk-making code serializes bind addresses into INIT/INIT-ACK address parameters. Socket bind/connect/listen paths use match and conflict helpers to enforce address ownership. Endpoint lookup uses `sctp_bind_addr_match()`.

## Risks
Address-list writer synchronization is assumed to be provided by the socket lock; callers that violate this can race RCU readers. Scope filtering is policy-sensitive and can unexpectedly remove all usable addresses. `sctp_bind_addrs_to_raw()` deliberately omits a single address, so callers must understand SCTP parameter semantics. Raw parsing trusts parameter lengths enough to advance through the buffer; malformed inputs must be validated by upper parsing. Duplicate/conflict logic depends on family-specific comparison callbacks.

## Test/Build Signals
Build coverage is SCTP core compilation. Runtime checks should cover single-address and multi-address bind serialization, wildcard bind expansion, IPv4/IPv6 scope filtering, address add/delete with RCU readers, duplicate raw address suppression, bind conflict detection across sockets, endpoint-bound-all detection, and behavior under different `net.sctp.scope_policy` values.
