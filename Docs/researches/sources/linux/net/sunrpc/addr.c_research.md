# Research: sources/linux/net/sunrpc/addr.c

## Purpose

`addr.c` implements SunRPC address conversion helpers. It converts IPv4/IPv6 socket addresses to and from presentation strings and RPC universal addresses used by rpcbind and NFSv4.

## Important APIs and Data Structures

- `rpc_ntop()` converts `sockaddr` IPv4 or IPv6 addresses to presentation strings.
- `rpc_pton()` parses presentation IPv4 or IPv6 strings into socket addresses in a given network namespace.
- `rpc_sockaddr2uaddr()` builds an RPC universal address string by appending the port as `.hibyte.lobyte`.
- `rpc_uaddr2sockaddr()` parses universal addresses back into `sockaddr_in` or `sockaddr_in6`.
- IPv6 helpers handle special text forms, v4-mapped addresses, and optional link-local scope IDs.

## Control Flow

Formatting dispatches on `sa_family`. IPv4 uses `%pI4`. IPv6 formats any, loopback, v4-mapped, and compressed canonical forms, and appends `%scope_id` for link-local addresses with a nonzero scope. Universal-address formatting omits IPv6 scope IDs and appends the encoded port bytes.

Parsing first chooses IPv6 when the input contains `:` and IPv4 otherwise. IPv4 parsing uses `in4_pton()`. IPv6 parsing uses `in6_pton()` with `%` as the scope delimiter, then accepts a scope only for link-local addresses; the scope can be a netdevice name resolved in the supplied net namespace or a numeric ID. Universal-address parsing splits the last two dot-separated numeric fields into low and high port bytes, parses the remaining address, and writes the port into the resulting sockaddr.

## Dependencies

The file depends on IPv4/IPv6 parser/formatter helpers, network namespace device lookup for IPv6 scopes, SunRPC protocol constants such as `RPCBIND_MAXUADDRLEN`, slab allocation for returned strings, and optional `CONFIG_IPV6`.

## Integration Points

SunRPC rpcbind, NFSv4, and transport code use these helpers to translate between kernel socket addresses and protocol-visible universal address strings. The exported symbols allow other SunRPC components or modules to share the conversion logic.

## Risks

Universal addresses are string formats with strict maximum lengths; truncation or missing NUL termination would corrupt parsing. IPv6 scope handling must reject scopes on non-link-local addresses and must use the correct net namespace for device-name lookup. The parser chooses IPv6 based on any colon, so callers must pass only IP presentation address strings, not full host:port forms. `rpc_sockaddr2uaddr()` drops IPv6 scope IDs by design, which matters for link-local addresses.

## Test and Build Signals

Build coverage should include `CONFIG_IPV6=y` and `CONFIG_IPV6=n`. Runtime tests should round-trip IPv4 and IPv6 universal addresses, special IPv6 any/loopback/v4-mapped forms, link-local addresses with numeric and interface-name scopes, invalid scope strings, oversized inputs, and malformed port byte suffixes.
