# Research: sources/linux/tools/testing/selftests/net/forwarding/ipip_hier_gre_keys.sh

## Purpose
Exercises hierarchical IPv4 GRE tunneling with independent input/output GRE keys, with GRE bound through dummy devices in underlay VRFs and overlay routing in separate VRFs.

## Important APIs/Data Structures
- `ALL_TESTS`: `gre_hier4`, `gre_mtu_change`
- functions: `setup_prepare`, `gre_hier4`, `gre_mtu_change`, `cleanup`

## Control Flow
Setup assigns six interfaces, enables forwarding/VRFs, creates hosts, then calls `sw1_hierarchical_create gre` and `sw2_hierarchical_create gre` with optional keying. `gre_hier4` validates H1-to-H2 reachability, MTU testing raises path MTUs for an oversized ping, and cleanup removes hierarchical tunnel, VLAN, dummy, VRF, and host state.

## Dependencies
- sources `lib.sh`, `ipip_lib.sh`
- uses command/helper families `vrf_`, `ping_`

## Integration Points
Integrates with the forwarding kselftest harness through `lib.sh` conventions: global interface role variables, `RET`/`EXIT_STATUS`, `log_test`, `check_err`/`check_fail`, `setup_wait`, and cleanup traps. It covers the hierarchical path in `ipip_lib.sh`.

## Risks
Primary risks are stale topology assumptions, missing kernel/iproute2 feature support, timing-sensitive packet counters, and incomplete cleanup leaving VRFs, VLANs, tunnels, qdiscs, or namespaces behind for later tests.

## Test/Build Signals
Passing signals are successful setup, nonzero expected packet counters or pings, `log_test` results without `check_err`/`check_fail`, and final `exit $EXIT_STATUS` equal to zero under kselftest.
