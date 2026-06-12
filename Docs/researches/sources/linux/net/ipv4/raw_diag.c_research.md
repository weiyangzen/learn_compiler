# Research: sources/linux/net/ipv4/raw_diag.c

## Purpose
This file implements SOCK_DIAG support for raw sockets. It lets netlink diagnostic clients dump, query, and optionally destroy IPv4 and IPv6 raw sockets while preserving the existing `inet_diag_req_v2` ABI layout.

## Important APIs and data structures
- `raw_get_hashinfo()` selects `raw_v4_hashinfo` or `raw_v6_hashinfo` by requested family.
- `raw_lookup()` matches a socket against `struct inet_diag_req_raw` fields using `raw_v4_match()` or `raw_v6_match()`.
- `raw_sock_get()` searches raw hash tables and takes a socket reference for single-socket dumps or destroy.
- `raw_diag_dump_one()` replies to a single query.
- `raw_diag_dump()` walks hash buckets for multipart dumps.
- `raw_diag_handler` registers the inet diag handler for `IPPROTO_RAW`.
- `__check_inet_diag_req_raw()` uses build-time assertions to verify ABI-compatible struct layout.

## Control flow
For a single request, the handler finds the matching raw socket under RCU, takes a reference, allocates a reply skb, fills an inet diag message with optional admin-only data, drops the reference, and unicasts the response. For dumps, it resumes from `cb->args[0]` bucket and `cb->args[1]` index, filters by net namespace, family, source/destination ports when supplied, and optional bytecode filter, then appends `NLM_F_MULTI` diag records until the skb fills. Destroy requests, when compiled, find the socket and call `sock_diag_destroy()` with `ECONNABORTED`.

## Dependencies
The file depends on inet diag, sock diag, raw IPv4 and optional raw IPv6 hash tables, raw socket match helpers, netlink capabilities, RCU hash walking, and module aliasing for netlink autoload.

## Integration points
Module initialization registers `raw_diag_handler` with inet diag, and exit unregisters it. User-space tools using `NETLINK_SOCK_DIAG` can query raw sockets for AF_INET and, when configured, AF_INET6.

## Risks
The ABI trick that reuses `inet_diag_req_v2.pad` as raw protocol is guarded by build-time assertions; any struct drift must preserve offsets. Dump continuation state must remain consistent across hash buckets. Destroy support depends on socket reference lifetime and `diag_destroy` behavior in `raw_prot`.

## Test and build signals
Build with inet diag and optional IPv6 should compile the handler and aliases. Runtime checks should include single raw socket lookup by protocol/address/interface, full dumps with continuation, bytecode-filtered dumps, non-admin versus admin attribute visibility, invalid family rejection, and destroy behavior when `CONFIG_INET_DIAG_DESTROY` is enabled.
