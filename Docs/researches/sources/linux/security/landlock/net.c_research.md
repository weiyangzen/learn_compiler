# Research: sources/linux/security/landlock/net.c

## Purpose
Implements Landlock TCP port rule insertion and socket bind/connect LSM hooks for network access control.

## Important APIs and Data Structures
- `landlock_append_net_rule()` stores a port rule keyed by network-byte-order TCP port.
- `current_check_access_socket()` validates sockaddr input, extracts port and audit data, checks domain rules, and logs denials.
- `hook_socket_bind()` enforces `LANDLOCK_ACCESS_NET_BIND_TCP`.
- `hook_socket_connect()` enforces `LANDLOCK_ACCESS_NET_CONNECT_TCP`.

## Control Flow
Rule insertion converts relative rights to absolute rights and inserts into the network-port RB tree. Bind/connect hooks skip non-TCP sockets, validate address family and length, handle AF_UNSPEC special cases, reject inconsistent socket/address families, initialize layer masks, find a matching port rule, unmask allowed layers, and return `-EACCES` with audit logging if any handled layer remains denied.

## Dependencies
Depends on INET sockets, IPv4/IPv6 sockaddr layouts, `sk_is_tcp()`, LSM socket hooks, Landlock credentials/rulesets/audit, and `CONFIG_INET`.

## Integration Points
Registered through `landlock_add_net_hooks()` from `setup.c`. Network rules are stored by `ruleset.c` under `LANDLOCK_KEY_NET_PORT` and added by syscall code outside this subset.

## Risks
Address validation intentionally returns protocol errors such as `-EINVAL` or `-EAFNOSUPPORT` before policy denial to preserve network stack semantics. AF_UNSPEC behavior differs between bind and connect. Erratum 1 depends on continuing to gate enforcement with `sk_is_tcp()`.

## Test/Build Signals
Requires `CONFIG_INET`; `net.h` stubs otherwise. Tests should cover IPv4, IPv6, AF_UNSPEC connect disconnect, AF_UNSPEC bind, non-TCP protocols, unmatched ports, and audit data for source/destination ports.
