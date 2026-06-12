# Research: sources/linux/tools/testing/selftests/net/ndisc_unsolicited_na_test.sh

## Purpose
This script tests IPv6 neighbor discovery handling for unsolicited Neighbor Advertisements, specifically the interaction between `drop_unsolicited_na`, `accept_untracked_na`, and interface forwarding. It validates the RFC9131-style behavior where routers may add a STALE neighbor entry only in the accepted configuration.

## Important APIs/Data Structures
Key variables define router/host interfaces, addresses, and namespace command wrappers. `setup()` configures sysctls under `net.ipv6.conf.<ifname>`, `link_up()` starts the veth pair, `start_tcpdump()` waits for an unsolicited NA, and `verify_ndisc()` checks `ip -6 neigh show ... nud stale`.

## Control Flow
The script parses pause options, checks root and tool availability, clears stale namespaces, then runs all eight boolean combinations. Each combination creates fresh host/router namespaces, configures sysctls and addresses while links are down, brings links up, captures the NA, verifies the neighbor table expectation, logs a pass/fail result, and cleans up.

## Dependencies
It sources `lib.sh`, uses `setup_ns`, and depends on root privileges, `ip`, `tcpdump`, IPv6 veth support, and the kernel sysctls under test.

## Integration Points
The router namespace is the device under test, while the host namespace emits unsolicited NAs through `ndisc_notify=1`. Kselftest pass/fail counters are maintained locally with `nsuccess`, `nfail`, and `ret`.

## Risks
Timing matters: the script depends on an unsolicited NA being emitted shortly after link-up and processed before neighbor verification. `start_tcpdump()` is synchronous and may affect timing, although it uses a bounded timeout.

## Test/Build Signals
The script prints one `TEST:` line per combination and final pass/fail counts. It exits `0` only if the sole accepted case creates a STALE entry and all other combinations do not.
