# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/spectrum/resource_scale.sh

## Purpose
This Spectrum-1 resource scale harness runs multiple mlxsw scale tests under several KVD profiles and checks both capacity and overflow behavior.

## Important APIs/Data Structures
`ALL_TESTS` includes router, tc flower, mirror GRE, tc police, port, RIF MAC profile, RIF counter, and port range. It uses profile data and helpers from `devlink_lib_spectrum.sh`.

## Control Flow
After reading KVD defaults, the harness loops over each test, sources `${current_test}_scale.sh`, then loops over KVD profiles and normal/overflow modes. For each case it sets the profile, computes target, runs setup, waits for ports, refreshes target, executes the test, optionally runs traffic validation, cleans up, and accumulates failure status.

## Dependencies
It sources forwarding `lib.sh`, `tc_common.sh`, and `devlink_lib_spectrum.sh`. It depends on all sourced scale modules, devlink reloads, jq, and mlxsw Spectrum-1 hardware.

## Integration Points
The file coordinates scale modules through naming conventions and overlays Spectrum-1 KVD profile testing on top of them.

## Risks
State leakage across profiles is the main risk. Cleanup restores KVD defaults, but failed sourced tests can leave shell variables or resources that affect later iterations.

## Test/Build Signals
Signals are per-test logs that include profile name, target, optional traffic result, and overflow result, with final exit status in `RET_FIN`.
