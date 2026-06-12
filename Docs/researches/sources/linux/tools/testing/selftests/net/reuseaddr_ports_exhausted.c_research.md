# Research: sources/linux/tools/testing/selftests/net/reuseaddr_ports_exhausted.c

## Purpose

`reuseaddr_ports_exhausted.c` validates TCP bind behavior when the ephemeral port range is exhausted and `ip_autobind_reuse` is enabled. It checks when two sockets can share a local port for future `connect()` use based on `SO_REUSEADDR`, `SO_REUSEPORT`, EUID, and listen state.

## Important APIs/Data Structures

- `struct reuse_opts` holds reuseaddr/reuseport option pairs for two sockets.
- `unreusable_opts` lists combinations that should reject the second bind.
- `reusable_opts` lists combinations where both sockets have `SO_REUSEADDR`.
- `bind_port()` opens a TCP socket, sets both reuse options, and binds to loopback with port zero.
- Three kselftest `TEST()` cases cover unreusable, reusable same-EUID, and reusable different-EUID scenarios.

## Control Flow

Each test iterates option combinations, calls `bind_port()` twice, and asserts whether the second bind should fail or succeed. The different-EUID test temporarily changes effective UID before each bind, then verifies that two bound sockets can exist but only one UID can reserve the port by entering `TCP_LISTEN`.

## Dependencies

The C test depends on `kselftest_harness.h`, TCP/IPv4 sockets, root privileges for `seteuid()` to test different EUIDs, and sysctl state prepared by the shell wrapper.

## Integration Points

`reuseaddr_ports_exhausted.sh` creates a namespace, narrows `ip_local_port_range` to one port, enables `ip_autobind_reuse`, and executes this binary. Together they exercise the kernel's bind and listen conflict rules under forced port exhaustion.

## Risks

Without the wrapper's single-port range, port exhaustion may not be reproduced. The different-EUID path requires privileges. The test encodes detailed policy rules; kernel policy changes need careful review.

## Test/Build Signals

`TEST_HARNESS_MAIN` reports assertion failures with kselftest formatting. Passing all three tests confirms the documented six reuse rules in the file header for the configured namespace.
