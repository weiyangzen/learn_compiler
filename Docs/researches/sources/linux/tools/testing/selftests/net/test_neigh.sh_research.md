# Research: sources/linux/tools/testing/selftests/net/test_neigh.sh

## Purpose
This shell selftest validates the neighbor table `extern_valid` flag for IPv4 ARP and IPv6 NDISC entries. It checks allowed and rejected configurations, state transitions, interface/carrier behavior, and garbage collection survival.

## Important APIs/Data Structures
- `TESTS` runs `extern_valid_ipv4` and `extern_valid_ipv6`.
- `setup()` creates two namespaces connected by a veth with IPv4 and IPv6 addresses.
- `extern_valid_common()` contains the shared test matrix parameterized by address family, target address, neighbor table name, and subnet prefix.
- The test uses `ip neigh`, `ip ntable`, `tc matchall drop`, and `jq` JSON parsing.

## Control Flow
For each address family, the script creates the topology and runs a sequence of checks: add an `extern_valid` entry; reject invalid NUD state; reject incompatible `use` on add; toggle the flag through replace; allow adding `managed` to an existing external entry; reject invalid replace state; verify administrative down flushes the entry; verify carrier loss does not flush it; confirm use-driven transition to reachable keeps the flag; drop packets and confirm failed probing returns to stale with the flag; and check both forced and periodic garbage collection preserve `extern_valid` while deleting comparable regular stale entries.

## Dependencies
Runtime dependencies include `lib.sh`, `jq`, `iproute2` with `extern_valid` support, root/network namespace capability, veth, IPv4/IPv6 neighbor tables, tc clsact/matchall for packet drop, and access to global neighbor table thresholds through `ip ntable`.

## Integration Points
The test is an iproute2-driven regression guard for kernel neighbor table semantics. It integrates namespace setup from `lib.sh`, `check_err`/`check_fail` result helpers, and global neighbor table tuning to trigger garbage collection.

## Risks
The garbage collection sections modify global neighbor table thresholds and timers in the initial namespace, which can affect concurrent tests. Timing calculations depend on kernel neighbor timer values and sleeps. Cleanup must restore thresholds and per-interface `gc_stale`; interruption during those sections could leave modified sysctls.

## Test/Build Signals
There is no compile step. Passing output is emitted through `log_test` for each IPv4 and IPv6 subcase. The script skips when `ip neigh help` does not advertise `extern_valid`.
