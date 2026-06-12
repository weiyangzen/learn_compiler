# Research: sources/linux/tools/testing/selftests/net/arp_ndisc_evict_nocarrier.sh

## Purpose
This script verifies IPv4 ARP and IPv6 neighbor-cache behavior for `{arp,ndisc}_evict_nocarrier`. It confirms entries are removed when the sysctl is enabled and retained when disabled on either per-interface or `all` settings.

## Important APIs/Data Structures
It defines fixed IPv4/IPv6 addresses, namespace variables produced by `setup_ns`, and `ret` as the accumulated result. It uses `ip`, `ping`, `sysctl`, `ip neigh get`, veth pairs, and `cleanup_ns` from `lib.sh`.

## Control Flow
IPv4 setup creates a root namespace side and peer namespace side, assigns addresses/routes, applies a sysctl, pings to establish ARP, verifies the neighbor entry, then brings the peer link down. IPv6 setup creates two namespaces, assigns addresses, applies the ndisc sysctl, pings to establish ND, and drops carrier. Six runners cover enabled, per-device disabled, and `all` disabled cases for ARP and ndisc.

## Dependencies
It requires root, veth, network namespaces, IPv6 support, sysctl availability, and ping. It sources `lib.sh` for namespace helpers and skip code.

## Integration Points
The top-level net Makefile runs it as a shell test. It exercises kernel neighbor cache eviction paths after carrier loss.

## Risks
IPv4 setup uses root namespace devices and default routes, so cleanup must run to restore state. The script notes possible failure if persistent MAC policy prevents expected ARP establishment.

## Test/Build Signals
Each case prints `ok` or `failed`. Final exit code is `ret`; zero means all six cases matched expected neighbor-cache state.
