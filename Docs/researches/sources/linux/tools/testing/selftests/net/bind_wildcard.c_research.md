# Research: sources/linux/tools/testing/selftests/net/bind_wildcard.c

## Purpose
This table-driven kselftest verifies TCP bind conflict rules among IPv4 wildcard/local addresses, IPv6 wildcard/local addresses, IPv4-mapped IPv6 addresses, `IPV6_V6ONLY`, `SO_REUSEADDR`, and `SO_REUSEPORT`.

## Important APIs/Data Structures
The fixture stores eight sockets and eight addresses. Variants encode two initial bind families/addresses, optional `ipv6_only` flags, and expected errno arrays for plain and reuse binds. Static address constants include IPv4 any/loopback and IPv4-mapped IPv6 any/loopback.

## Control Flow
Setup builds addresses for the two variant-specific binds and six canonical follow-up binds: IPv4 any, IPv4 loopback, IPv6 any, IPv6 loopback, IPv4-mapped any, and IPv4-mapped loopback. Each test (`plain`, `reuseaddr`, `reuseport`) loops over all eight sockets. `bind_socket()` creates the socket, applies `IPV6_V6ONLY` or reuse option when needed, copies the first bound port to subsequent addresses, binds, and checks the variant's expected result.

## Dependencies
It depends on IPv4/IPv6 TCP socket support, IPv4-mapped IPv6 behavior, and kselftest harness.

## Integration Points
The top-level net Makefile builds it as a generated program. It is regression coverage for shared IPv4/IPv6 bind lookup rules.

## Risks
The expected matrix is dense; adding address-family behavior requires careful updates across plain and reuse arrays. Some systems can disable IPv4-mapped IPv6 behavior by configuration.

## Test/Build Signals
Pass means all matrix entries match expected success or `EADDRINUSE`. Failures identify wildcard/local conflict regressions or reuse-option changes.
