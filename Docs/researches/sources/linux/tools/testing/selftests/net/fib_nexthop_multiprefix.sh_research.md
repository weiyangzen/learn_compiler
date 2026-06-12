# Research: sources/linux/tools/testing/selftests/net/fib_nexthop_multiprefix.sh

## Purpose
`fib_nexthop_multiprefix.sh` validates that cached route exceptions are handled correctly when one nexthop object is shared by multiple destination prefixes. It creates per-destination PMTU exceptions for several remote hosts and verifies each host retains the correct cached MTU.

## Important APIs/data structures
The topology has host namespace `h0`, router `r1`, and remote hosts `h1` through `h3`. Arrays `h[]` and `r[]` hold namespace names. Nexthop IDs 4 and 6 are created in `h0` for IPv4 and IPv6 routes. Helper functions include `create_ns`, `setup`, `change_mtu`, `validate_v4_exception`, and `validate_v6_exception`.

## Control flow
The script cleans up stale namespaces, creates the topology, and waits briefly. It pings each remote host from `h0` on each online CPU to populate per-CPU cached routes. It then changes MTUs on each remote link to 1300, 1350, and 1400, sends oversized pings to generate PMTU exceptions, and checks `ip route get` output for the expected cached MTU per destination. Finally it rechecks without new pings and deletes selected routes and nexthop objects to exercise cleanup paths.

## Dependencies
Dependencies include `lib.sh`, `ip`, ping/ping6, taskset, namespace support, veth, IPv4 forwarding and IPv6 forwarding sysctls, nexthop object support, and route-cache/exception behavior visible through `ip route get`.

## Integration points
The script targets FIB nexthop object internals through public `ip nexthop` and route commands. It is especially relevant to kernel code that stores cached route state in `fib_nh`/`fib6_nh` shared by multiple prefixes.

## Risks
CPU enumeration assumes `/sys/devices/system/cpu/online` can be transformed by `seq ${cpus/-/ }`, which may not handle every CPU-list format. PMTU generation depends on ping sizes, link MTU changes, and route output formatting. The script uses literal namespace names like `h1` in `change_mtu`, while namespace variables hold generated names elsewhere, relying on `setup_ns` naming behavior.

## Test/build signals
Failures during initial pings set `ret=1` and skip PMTU exception validation. Successful validations log OK for each IPv4/IPv6 host and MTU combination; cleanup always runs at the end.
