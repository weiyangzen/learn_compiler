# Research: sources/linux/tools/testing/selftests/net/fib-onlink-tests.sh

## Purpose
`fib-onlink-tests.sh` validates IPv4 and IPv6 route installation with the `onlink` nexthop flag. It covers main-table, VRF-table, and policy-routing-table routes, including connected gateways, recursive gateways, v4-mapped IPv6 gateways, multipath forms, invalid local/multicast gateways, and missing device arguments.

## Important APIs/data structures
The script uses associative arrays for veth names (`NETIFS`), IPv4/IPv6 endpoint addresses, host-route test prefixes, connected and recursive gateways, and v4-mapped gateway values. Constants include `VRF=lisa`, `VRF_TABLE=1101`, and `PBR_TABLE=101`. Helpers `run_ip`, `run_ip_mpath`, `run_ip6`, and `run_ip6_mpath` install routes and log expected return codes.

## Control flow
`setup()` creates two namespaces, a VRF in `ns1`, four veth pairs, VRF enslaved interfaces, IPv4/IPv6 addresses, and default IPv6 routes. `run_onlink_tests()` runs IPv4 valid/invalid sections, then IPv6 valid/invalid sections. Each case executes an `ip route add ... onlink` command and asserts whether iproute2/kernel accept or reject it. Cleanup deletes the namespaces.

## Dependencies
Dependencies include `lib.sh`, `ip`, network namespaces, veth, VRF, IPv6, and route installation support for the tested onlink forms. It assumes Bash associative arrays.

## Integration points
The test directly targets kernel FIB validation through the iproute2 CLI. It exercises both normal routing tables and VRF-associated tables to catch table-specific validation differences.

## Risks
The helper `run_ip_mpath()` contains a dev-variable normalization block even though it has no local `dev` parameter; it is harmless but stale. Expected exit code `2` for invalid `ip route add` cases is coupled to iproute2's error mapping. Link-local address discovery must succeed before IPv6 invalid tests can run.

## Test/build signals
The script prints per-case OK/FAIL lines and final pass/fail counts. It exits with the number of failed tests, so nonzero exit means at least one route validation expectation failed.
