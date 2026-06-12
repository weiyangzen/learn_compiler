# Research: sources/linux/security/tomoyo/network.c

## Purpose
Implements TOMOYO network policy parsing, audit formatting, ACL matching, and LSM-facing socket permission helpers for INET and UNIX-domain sockets.

## Important APIs/Data Structures
`tomoyo_parse_ipaddr_union()`, `tomoyo_print_ip()`, `tomoyo_write_inet_network()`, `tomoyo_write_unix_network()`, and `tomoyo_socket_*_permission()` are the exported helpers used by policy loaders and TOMOYO LSM hooks. Local data carriers include `tomoyo_addr_info`, `tomoyo_inet_addr_info`, `tomoyo_unix_addr_info`, and protocol/operation-to-MAC-index tables `tomoyo_inet2mac` and `tomoyo_unix2mac`.

## Control Flow
Policy writes parse protocol and operation tokens, then parse address or group and port/name unions before calling `tomoyo_update_domain()`. Runtime socket hooks normalize the socket family/type into `tomoyo_addr_info`, extract sockaddr details, initialize a request with `tomoyo_init_request_info()`, run `tomoyo_check_acl()` against INET or UNIX ACL predicates, and audit/retry through `tomoyo_supervisor()`.

## Dependencies
Depends on TOMOYO common policy types and helpers from `common.h`, Linux socket address layouts, address parsers `in4_pton()`/`in6_pton()`, SRCU read locking through TOMOYO, and kernel allocation/free helpers.

## Integration Points
Called from `tomoyo.c` socket LSM wrappers for bind, connect, listen, and sendmsg. It also feeds policy management via domain ACL updates and audit output consumed by the TOMOYO userspace/securityfs interface.

## Risks
Address length checks must precede sockaddr casts; UNIX socket paths may be non-NUL abstract names and require `tomoyo_encode2()`. Permission bit merging races are intentionally minimized with READ/WRITE_ONCE, and raw sockets reinterpret protocol as the policy port, so policy compatibility depends on that convention.

## Test/Build Signals
Build coverage comes from `CONFIG_SECURITY_TOMOYO` compiling the TOMOYO object set. Useful behavioral tests are TOMOYO policy load/readback plus bind/connect/sendmsg/listen attempts over IPv4, IPv6, raw, and UNIX sockets with allow/deny/audit modes.
