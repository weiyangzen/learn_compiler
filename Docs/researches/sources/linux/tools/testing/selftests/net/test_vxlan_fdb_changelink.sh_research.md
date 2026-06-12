# Research: sources/linux/tools/testing/selftests/net/test_vxlan_fdb_changelink.sh

## Purpose
This shell selftest checks VXLAN FDB behavior when VXLAN link attributes are changed. It verifies that appended default remotes survive `ip link set`, and that multicast group membership follows remote changes between multicast and unicast destinations.

## Important APIs/Data Structures
- `ALL_TESTS` includes `test_set_remote` and `test_change_mc_remote`.
- `check_remotes()` counts all-zero VXLAN FDB entries on device `vx`.
- `fmt_remote()` converts an address into either `group <addr>` for multicast or `remote <addr>` for unicast.
- `change_remote()` updates the VXLAN remote/group through `ip link set dev vx type vxlan ...`.
- `check_membership()` inspects `netstat -n --groups` for interface `v1` multicast memberships.

## Control Flow
The script sources `lib.sh` and runs tests through the common `tests_run` framework. `test_set_remote()` creates a VXLAN device, appends two all-zero FDB remotes, changes the VXLAN default remote, and checks both FDB entries remain. `test_change_mc_remote()` creates a veth underlay and VXLAN with multicast group `224.1.1.1`, checks group membership, changes the remote to `224.1.1.2`, checks membership moved, then changes to unicast `192.0.2.2` and checks no multicast memberships remain.

## Dependencies
Runtime dependencies include `lib.sh`, `iproute2`, bridge FDB commands, VXLAN, veth, `netstat` for multicast group inspection, and the common deferred cleanup scope helpers.

## Integration Points
The test targets VXLAN changelink behavior through iproute2 and kernel VXLAN device state. It uses common `adf_ip_link_add`, `adf_ip_link_set_up`, `check_err`, `check_err_fail`, `check_command`, `tests_run`, and `defer_scopes_cleanup` helpers from the selftest library.

## Risks
`check_remotes()` greps textual bridge output rather than JSON, so formatting changes can affect it. `check_membership()` parses `netstat --groups`, which may vary across net-tools versions. The multicast membership check is scoped to interface `v1` and fixed multicast groups.

## Test/Build Signals
There is no compile step. Passing output comes from `log_test` in the common test runner for default-remote preservation and multicast membership transitions. The multicast test is skipped if `netstat` is unavailable.
