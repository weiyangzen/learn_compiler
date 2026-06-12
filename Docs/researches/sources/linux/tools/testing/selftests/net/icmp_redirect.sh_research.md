# Research: sources/linux/tools/testing/selftests/net/icmp_redirect.sh

## Purpose
Tests IPv4 and IPv6 ICMP redirect exceptions and PMTU exceptions across legacy routes, nexthop-object routes, and VRF/non-VRF host configurations.

## Important APIs/data structures
Key functions include `setup`, `create_vrf`, `change_h2_mtu`, `check_exception`, `run_ping`, `initial_route_legacy`, `replace_route_legacy`, `initial_route_new`, `replace_route_new`, `check_connectivity`, and `do_test`. It uses namespaces `h1`, `h2`, `r1`, `r2`, bridge `br0`, optional VRF `red`, and link-local gateway addresses.

## Control flow
For each routing mode, the script cleans up, builds the topology, installs initial routes via `r1`, verifies connectivity, changes `r1` routes to force redirects via `r2`, checks cached exceptions, changes MTU to create PMTU exceptions, resets routes, and repeats with exception order reversed.

## Dependencies
It sources `lib.sh` and uses `ip`, `ping`/`ping6`, sysctls, bridges, VRFs, nexthop objects when supported, and route output parsing with `grep`.

## Integration points
It exercises redirect handling, PMTU cache behavior, IPv6 link-local gateways, VRF routing tables, and the newer nexthop object API.

## Risks
The test parses `ip route get` output and marks some IPv6 checks as expected failures through `log_test`'s `xfail` parameter. Redirect and PMTU cache expiry timing can affect results.

## Test/build signals
The script reports passed, failed, and xfailed counts. Success requires connectivity after each transition and expected route-cache text for redirect and MTU exceptions.
