# Research: sources/linux/tools/testing/selftests/net/forwarding/router_broadcast.sh

## Purpose
This test validates IPv4 directed and limited broadcast behavior on a router with three connected host networks. It confirms that broadcasts are not forwarded by default, that directed broadcast forwarding can be enabled, and that local subnet and limited broadcast cases behave as expected.

## Important APIs/Data Structures
The script defines `ALL_TESTS=ping_ipv4` and `NUM_NETIFS=6`. It creates three host VRFs and a router with three routed ports. Important helpers are `bc_forwarding_disable`, `bc_forwarding_enable`, `bc_forwarding_restore`, `ping_test_from`, and `ping_ipv4`.

## Control Flow
Setup creates host VRFs, routes, router addresses, and enables forwarding. The test disables broadcast forwarding, sends pings to subnet broadcast and limited broadcast addresses, and expects only local router replies. It then enables broadcast forwarding and expects directed broadcasts to reach remote hosts while same-subnet directed broadcasts are dropped.

## Dependencies
It sources `lib.sh` and uses `ip route`, `sysctl` or proc-style broadcast forwarding controls through helpers, ping source/interface support, VRFs, and forwarding setup helpers.

## Integration Points
The file integrates IPv4 routing, per-interface broadcast forwarding controls, and VRF-scoped host routes. It covers directed broadcast forwarding behavior at the L3 router boundary.

## Risks
Broadcast handling is sensitive to sysctl state, reverse-path or firewall defaults, and ping implementation behavior. Remote host replies to broadcast can vary by stack configuration. Cleanup must restore broadcast forwarding state even if a middle assertion fails.

## Test/Build Signals
Each scenario logs a result after `ping_test_from`, using success or expected failure status. The script has no build stage and exits via `EXIT_STATUS`.
