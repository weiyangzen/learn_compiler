# Research: sources/linux/tools/testing/selftests/net/forwarding/ipmr.c

## Purpose
Exercises IPv4 multicast routing (`ipmr`) kernel control paths through raw multicast sockets, setsockopt MRT operations, route-netlink multicast cache updates, VIF lifecycle behavior, and cleanup during network namespace teardown.

## Important APIs/Data Structures
- functions: `nl_sendmsg_mfc`, `FIXTURE`, `FIXTURE_VARIANT`, `FIXTURE_VARIANT_ADD`, `FIXTURE_SETUP`, `FIXTURE_TEARDOWN`, `TEST_F`, `TEST_HARNESS_MAIN`
- C structures/macros: `FIXTURE(ipmr)`, `FIXTURE_VARIANT(ipmr)`, `struct mfc_attr`, `nl_add_rtattr`, `nl_sendmsg_mfc`, and tests such as `mrt_init`, `mrt_add_vif_register`, `mrt_add_mfc_netlink`, `mrt_del_mfc_netlink_netns_dismantle`, `mrt_table_flush`

## Control Flow
The kselftest fixture unshares a network namespace, opens a route netlink socket and raw IGMP socket, creates a veth pair, and records the VIF ifindex. Tests initialize/destroy multicast routing, add/delete register and ifindex VIFs, add/delete MFC entries through both setsockopt and netlink, verify `/proc/net/ip_mr_vif` and `/proc/net/ip_mr_cache`, exercise no-VIF and removed-device error paths, and flush table state.

## Dependencies
- uses command/helper families `ip`, `setsockopt`, `socket`, `send(`, `recv(`, `unshare`, `system(`
- uses Linux multicast route headers, route netlink, raw sockets, `unshare(CLONE_NEWNET)`, `ip link`, `/proc/net/ip_mr_*`, and `kselftest_harness.h`

## Integration Points
Builds as a kselftest harness binary; each `TEST_F` runs inside the fixture and relies on namespace isolation instead of the forwarding shell harness.

## Risks
Risks include requiring raw-socket and namespace privileges, IPv4-only variant coverage despite variant abstraction, fragile `/proc` text greps, and assumptions about exact kernel errno behavior for removed VIFs and netlink MFC validation.

## Test/Build Signals
Passing signals are all `ASSERT_*` checks succeeding, expected zero or negative netlink ACK errors, visible `/proc/net/ip_mr_*` rows where required, and `TEST_HARNESS_MAIN` returning success.
