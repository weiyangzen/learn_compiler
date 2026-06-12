# Research: sources/linux/tools/testing/selftests/net/forwarding/ip6gre_flat_keys.sh

## Purpose
Exercises flat IPv6-underlay GRE tunneling with independent input/output GRE keys, carrying both IPv4 and IPv6 overlay traffic between H1 and H2 while overlay and underlay share VRF placement as defined by `ip6gre_lib.sh`.

## Important APIs/Data Structures
- `ALL_TESTS`: `gre_flat`, `gre_mtu_change`, `gre_flat_remote_change`
- functions: `setup_prepare`, `gre_flat`, `gre_mtu_change`, `gre_flat_remote_change`, `cleanup`

## Control Flow
Setup maps six interfaces to host, overlay, and underlay roles, enables forwarding, prepares VRFs, creates hosts, then calls `sw1_flat_create` and `sw2_flat_create` with the file-specific key arguments. Test flow sends IPv4-in-IPv6 and IPv6-in-IPv6 traffic, verifies MTU behavior, changes tunnel local/remote IPv6 endpoints, retests, restores endpoints, and cleans both tunnel endpoints.

## Dependencies
- sources `lib.sh`, `ip6gre_lib.sh`
- uses command/helper families `vrf_`

## Integration Points
Integrates with the forwarding kselftest harness through `lib.sh` conventions: global interface role variables, `RET`/`EXIT_STATUS`, `log_test`, `check_err`/`check_fail`, `setup_wait`, and cleanup traps. This is a thin scenario over `ip6gre_lib.sh`; most topology and traffic mechanics live there.

## Risks
Primary risks are stale topology assumptions, missing kernel/iproute2 feature support, timing-sensitive packet counters, and incomplete cleanup leaving VRFs, VLANs, tunnels, qdiscs, or namespaces behind for later tests.

## Test/Build Signals
Passing signals are successful setup, nonzero expected packet counters or pings, `log_test` results without `check_err`/`check_fail`, and final `exit $EXIT_STATUS` equal to zero under kselftest.
