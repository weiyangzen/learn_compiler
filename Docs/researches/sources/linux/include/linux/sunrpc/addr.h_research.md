# Research: sources/linux/include/linux/sunrpc/addr.h

## Purpose
Provides SUNRPC sockaddr conversion, comparison, copy, port, and scope helpers for IPv4 and IPv6 addresses.

## Important APIs/data structures
`rpc_ntop()`, `rpc_pton()`, `rpc_sockaddr2uaddr()`, `rpc_uaddr2sockaddr()`, `rpc_get_port()`, `rpc_set_port()`, `rpc_cmp_addr*()`, `rpc_cmp_addr_port()`, `rpc_copy_addr()`, and `rpc_get_scope_id()` are the key APIs.

## Control flow
Helpers switch on `sa_family` to handle IPv4 or IPv6, with IPv6 scope comparison active only when IPv6 support is enabled. Universal-address conversion bridges sockaddr values and rpcbind string forms.

## Dependencies
Depends on socket, IPv4/IPv6 sockaddr types, byte-order conversion, network namespaces, and optional IPv6 address helpers.

## Integration points
Used by RPC client/server bind, rpcbind, transport matching, multipath address checks, and peer/local address display.

## Risks
Ports are intentionally ignored by `rpc_cmp_addr()` but included by `rpc_cmp_addr_port()`. IPv6 link-local scope IDs must be preserved, and callers must provide enough destination storage for copies.

## Test/build signals
IPv4-only and IPv6-enabled builds, rpcbind registration, NFS mount address parsing, link-local IPv6 tests, and transport reuse tests are relevant signals.
