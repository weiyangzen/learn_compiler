# Research: sources/linux/tools/testing/selftests/net/stress_reuseport_listen.c

## Purpose

`stress_reuseport_listen.c` stress-tests TCP listening socket setup when many IPv6 virtual IP addresses share the same port and each address has many `SO_REUSEPORT` listeners. The program measures the time needed to transition all bound sockets into `LISTEN`.

## Important APIs and Data Structures

The primary helper is `bind_reuseport_sock6`, which allocates an array of listener file descriptors, creates `AF_INET6/SOCK_STREAM` sockets, enables `SO_REUSEPORT`, binds each socket to port `443`, and increments the low 32 bits of the IPv6 address for each VIP. `main` parses `<nr_vips> <nr_socks_per_vip>`, calls the helper, times the `listen()` loop with `CLOCK_MONOTONIC`, prints elapsed time, and closes all sockets.

Important constants are `IP6_LADDR_START=2401:dead::1`, `IP6_LPORT=443`, `NSEC_PER_SEC`, and `NSEC_PER_USEC`. The only dynamic data structure is the flat `int *lfds` array containing `nr_vips * nr_socks_per_vip` sockets.

## Control Flow

The program validates exactly two positive numeric arguments, stores them globally, binds all sockets before any `listen()` call, records start time, calls `listen(fd, 0)` for every socket, records end time, prints the aggregate timing, closes sockets, and frees the descriptor array. It exits immediately through `error(1, ...)` on allocation, socket, option, bind, time, or listen failures.

## Dependencies

It depends on libc socket APIs, IPv6 support, `SO_REUSEPORT`, and the ability to bind non-local IPv6 addresses in the surrounding namespace. The companion shell wrapper enables `net.ipv6.ip_nonlocal_bind=1` and raises `ulimit -n` so the default stress size can bind 24,000 sockets.

## Integration Points

The binary is run by `stress_reuseport_listen.sh` inside an isolated network namespace. It exercises the kernel's TCP bind/listen path, reuseport listener bookkeeping, and IPv6 address binding logic.

## Risks

The code uses `atoi`, so malformed numeric strings beyond the simple positivity check are not rejected strongly. Large argument values can exhaust file descriptors or memory. The printed microsecond field uses total elapsed microseconds rather than a fractional remainder, so the output is useful as a coarse stress signal rather than precise formatting.

## Test and Build Signals

Build success requires compiling the C file into `stress_reuseport_listen`. Runtime success is a zero exit and a line like `listen 24000 socks took ...`; failures are immediate `error()` diagnostics for socket setup or listen failures.
