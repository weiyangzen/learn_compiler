# Research: sources/linux/tools/testing/selftests/net/ip6_tunnel.sh

## Purpose
This test verifies IPv4-over-IPv6 and IPv6-over-IPv6 tunnel operation using `ip6tnl` devices between two isolated namespaces.

## Important APIs and Data Structures
`setup_prepare()` uses `setup_ns` from `lib.sh` to create `ns1` and `ns2`, creates a veth transport pair, assigns IPv6 transport addresses, and creates `tunnel4` in `mode ipip6` and `tunnel6` in `mode ip6ip6` on both sides.

## Control Flow
The script sets `set -e`, installs cleanup, builds the topology, then sends one IPv4 ping over `tunnel4` from `ns1` to `172.0.0.2` and one IPv6 ping over `tunnel6` from `ns1` to `2001:db8:6::2`.

## Dependencies
It depends on bash, `lib.sh`, iproute2 namespace/tunnel support, ping, IPv6, and privileges to create namespaces and tunnel devices.

## Integration Points
It integrates with the shared selftests networking library for namespace creation and cleanup. The kernel paths under test are `ip6tnl` in `ipip6` and `ip6ip6` modes.

## Risks
The script only verifies one direction from `ns1`; asymmetric regressions in reverse traffic beyond ping replies may not be covered. Cleanup also deletes `transport1` in case namespace setup failed before shared cleanup can remove it.

## Test/Build Signals
No compile step exists. Success is silent aside from ping output redirection and zero exit status; a failed tunnel setup or ping causes a nonzero exit because of `set -e`.
