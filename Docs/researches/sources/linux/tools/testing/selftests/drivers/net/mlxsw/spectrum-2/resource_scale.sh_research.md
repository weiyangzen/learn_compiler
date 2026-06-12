# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/resource_scale.sh

## Purpose
This is the Spectrum-2-plus resource scale harness for mlxsw. It runs multiple scale tests against current devlink resource sizes and verifies both capacity and overflow behavior.

## Important APIs/Data Structures
`ALL_TESTS` lists router, tc flower, mirror GRE, tc police, port, RIF MAC profile, RIF counter, and port range tests. `current_test` selects a sourced `${current_test}_scale.sh` file. Per-test netif counts are read from uppercase variables such as `TC_FLOWER_NUM_NETIFS`.

## Control Flow
The harness enforces `mlxsw_only_on_spectrum 2+`, then for each selected test sources its implementation, computes a target for normal and overflow modes, runs setup and `setup_wait_n`, refreshes target, calls `${current_test}_test`, optionally calls `${current_test}_traffic_test`, runs cleanup, and reloads devlink.

## Dependencies
It sources forwarding `lib.sh`, `tc_common.sh`, `devlink_lib.sh`, and `../mlxsw_lib.sh`. It relies on sibling wrapper files and parent scale implementations.

## Integration Points
This file coordinates independent scale-test modules through a naming convention: `_get_target`, `_setup_prepare`, `_test`, optional `_traffic_test`, and `_cleanup`.

## Risks
Sourcing multiple scripts into one shell can leak variables or functions across tests. The harness mitigates hardware state leaks with per-test cleanup and devlink reload, but failed tests can still affect later capacity readings.

## Test/Build Signals
Each test logs normal target success, optional traffic-test success, and overflow rejection. The final exit status ORs per-test failures through `RET_FIN`.
