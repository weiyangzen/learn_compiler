# Research: sources/linux/drivers/interconnect/icc-kunit.c

## Purpose
`icc-kunit.c` contains KUnit tests for core interconnect behavior. It constructs a small in-memory topology and verifies node linking, bandwidth aggregation, tag propagation, enable/disable behavior, and bulk helper interactions.

## Important APIs/Data Structures
The test topology has CPU and GPU masters feeding a BUS node and DDR endpoint. `struct test_node_data` describes static node IDs, names, and links. `struct icc_test_priv` stores a mock `icc_provider`, a KUnit platform device, and created `icc_node` pointers. Helper functions include `get_node()`, `icc_test_init()`, `icc_test_exit()`, `icc_test_create_path()`, and `icc_test_destroy_path()`.

## Control Flow
Suite initialization allocates a platform device, registers a provider with no-op `set()`, standard aggregation, dummy xlate, and zero `get_bw()`, creates nodes, links them, and calls `icc_sync_state()`. Individual tests then assert topology integrity, create mock paths with request entries inserted into node request lists, call framework functions, and inspect aggregated node bandwidth. Exit removes nodes and deregisters the provider.

## Dependencies
The file depends on KUnit, KUnit platform device helpers, interconnect core/provider headers, `internal.h` for `struct icc_path`, and the bulk APIs declared by normal interconnect headers.

## Integration Points
The suite directly exercises exported functions from `core.c` and `bulk.c` without relying on device tree lookup. It is an important contract test for `icc_std_aggregate()`, `icc_set_bw()`, `icc_set_tag()`, `icc_enable()`, `icc_disable()`, and bulk operations.

## Risks
Mock paths bypass `icc_get()`, so the tests validate aggregation and lifecycle pieces but not BFS path discovery or OF translation. The test manually edits request lists; if private path internals change, tests must be updated with the framework. Calling `icc_sync_state()` uses global core state and may interact with other KUnit suites if run in a shared interconnect environment.

## Test/Build Signals
The file is itself the test signal: KUnit suite name is `interconnect`. Expected assertions include BUS average bandwidth summing CPU and GPU requests, peak bandwidth using max semantics, and bulk enable changing aggregation after `icc_bulk_set_bw()` alone leaves disabled requests inactive.
