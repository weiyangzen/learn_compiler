# Research: sources/linux/include/linux/inet.h

## Purpose
Declares kernel helpers for parsing and formatting textual IPv4/IPv6 addresses.

## Important APIs/Data Structures
Defines `INET_ADDRSTRLEN` and `INET6_ADDRSTRLEN`, and declares `in_aton()`, `in4_pton()`, `in6_pton()`, `inet_pton_with_scope()`, and `inet_addr_is_any()`.

Representative macros/constants: `INET_ADDRSTRLEN`, `INET6_ADDRSTRLEN`.
Representative prototypes/inlines: `extern __be32 in_aton(const char *str);`; `extern int in4_pton(const char *src, int srclen, u8 *dst, int delim, const char **end);`; `extern int in6_pton(const char *src, int srclen, u8 *dst, int delim, const char **end);`; `bool inet_addr_is_any(struct sockaddr_storage *addr);`.

## Control Flow
Callers parse strings into binary address buffers, optionally with delimiters or scope handling, then use the resulting sockaddr/storage in networking setup.

## Dependencies
- Direct includes: `linux/types.h`, `net/net_namespace.h`, `linux/socket.h`.

## Integration Points
Depends on networking types including `struct net` and sockaddr storage definitions, and is used by sysctl, boot parameters, module parameters, and network configuration code.

## Risks
Destination buffers must be correctly sized. Scope-aware parsing requires the right network namespace, and delimiter/end-pointer handling is easy to misuse.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes.
