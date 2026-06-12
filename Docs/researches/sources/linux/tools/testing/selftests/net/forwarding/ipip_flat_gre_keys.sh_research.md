# Research: sources/linux/tools/testing/selftests/net/forwarding/ipip_flat_gre_keys.sh

## Purpose
Exercises flat IPv4 GRE tunneling with independent input/output GRE keys, carrying IPv4 overlay traffic between H1 and H2 over an IPv4 underlay shared with the overlay VRF model.

## Important APIs/Data Structures
- `ALL_TESTS`: `gre_flat4`, `gre_mtu_change`
- functions: `setup_prepare`, `gre_flat4`, `gre_mtu_change`, `cleanup`

## Control Flow
Setup assigns six interfaces, enables forwarding/VRFs, creates hosts, then calls `sw1_flat_create gre` and `sw2_flat_create gre` with the file-specific keying mode. `gre_flat4` uses `ping_test` from H1 to H2; `gre_mtu_change` delegates the oversized-packet MTU validation to `ipip_lib.sh`; cleanup destroys SW2, SW1, hosts, VRFs, and forwarding state.

## Dependencies
- sources `lib.sh`, `ipip_lib.sh`
- uses command/helper families `vrf_`, `ping_`

## Integration Points
Integrates with the forwarding kselftest harness through `lib.sh` conventions: global interface role variables, `RET`/`EXIT_STATUS`, `log_test`, `check_err`/`check_fail`, `setup_wait`, and cleanup traps. The file is a scenario wrapper over `ipip_lib.sh`.

## Risks
Primary risks are stale topology assumptions, missing kernel/iproute2 feature support, timing-sensitive packet counters, and incomplete cleanup leaving VRFs, VLANs, tunnels, qdiscs, or namespaces behind for later tests.

## Test/Build Signals
Passing signals are successful setup, nonzero expected packet counters or pings, `log_test` results without `check_err`/`check_fail`, and final `exit $EXIT_STATUS` equal to zero under kselftest.
