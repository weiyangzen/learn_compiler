# Research: sources/linux/tools/testing/selftests/net/forwarding/ip6gre_hier_keys.sh

## Purpose
Exercises hierarchical IPv6-underlay GRE tunneling with independent input/output GRE keys, where GRE devices are attached to overlay VRFs and bound through dummy underlay devices in separate VRFs.

## Important APIs/Data Structures
- `ALL_TESTS`: `gre_hier`, `gre_mtu_change`, `gre_hier_remote_change`
- functions: `setup_prepare`, `gre_hier`, `gre_mtu_change`, `gre_hier_remote_change`, `cleanup`

## Control Flow
Setup prepares host, overlay, and underlay roles, then calls `sw1_hierarchical_create` and `sw2_hierarchical_create` with optional key arguments. Tests validate IPv4-in-IPv6 and IPv6-in-IPv6 forwarding, raise tunnel path MTUs for large pings, change dummy-backed tunnel endpoints, retest, restore endpoints, and unwind the hierarchy.

## Dependencies
- sources `lib.sh`, `ip6gre_lib.sh`
- uses command/helper families `vrf_`

## Integration Points
Integrates with the forwarding kselftest harness through `lib.sh` conventions: global interface role variables, `RET`/`EXIT_STATUS`, `log_test`, `check_err`/`check_fail`, `setup_wait`, and cleanup traps. It validates the hierarchical branch of `ip6gre_lib.sh` rather than duplicating tunnel plumbing.

## Risks
Primary risks are stale topology assumptions, missing kernel/iproute2 feature support, timing-sensitive packet counters, and incomplete cleanup leaving VRFs, VLANs, tunnels, qdiscs, or namespaces behind for later tests.

## Test/Build Signals
Passing signals are successful setup, nonzero expected packet counters or pings, `log_test` results without `check_err`/`check_fail`, and final `exit $EXIT_STATUS` equal to zero under kselftest.
