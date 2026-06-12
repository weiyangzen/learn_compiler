# Research: sources/linux/tools/testing/selftests/net/forwarding/router_vid_1.sh

## Purpose
This selftest validates routing through VLAN ID 1, a historically special VLAN value. It checks that VLAN upper `$h1.1` can forward IPv4 and IPv6 traffic through a router to a remote host.

## Important APIs/Data Structures
The script defines IPv4 and IPv6 ping tests with `NUM_NETIFS=4`. It creates VLAN ID 1 on the host side, host VRFs, router interfaces, and standard routes between 192.0.2.0/24 and 198.51.100.0/24 plus IPv6 equivalents.

## Control Flow
Setup maps the four interfaces, creates hosts and router, enables forwarding, and waits. The ping helpers send IPv4 and IPv6 traffic from `$h1.1` to H2. Cleanup removes routes, VLAN upper state, addresses, forwarding state, and VRFs.

## Dependencies
It sources `lib.sh` and relies on VLAN upper creation, `ip route`, VRF helpers, forwarding helpers, and ping utilities.

## Integration Points
The file targets VLAN upper handling for VID 1 in routed forwarding. It is relevant because VID 1 often intersects with default PVID and bridge defaults in other tests, even though this script uses a direct routed VLAN upper.

## Risks
VID 1 may be treated specially by some hardware or bridge defaults, causing behavior that differs from ordinary VLAN IDs. The test is reachability-only and does not inspect tag preservation directly.

## Test/Build Signals
The only functional signals are successful IPv4 and IPv6 pings from `$h1.1`. There is no build step; kselftest shell status is final.
