# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/queue_stack_map.c

## Purpose
This test validates queue and stack BPF map semantics for push, peek, pop, lookup/update/delete rejection, overflow, and empty-map behavior.

## Important APIs/data structures
- Anonymous enum defines `MAP_SIZE`, `MAX_ENTRIES`, and key/value sizing constants.
- `test_queue_stack_map_by_type(int type)` runs the same operation sequence for `BPF_MAP_TYPE_QUEUE` and `BPF_MAP_TYPE_STACK`.
- Uses `bpf_map_create()`, `bpf_map_update_elem()`, `bpf_map_lookup_elem()`, `bpf_map_lookup_and_delete_elem()`, and `bpf_map_delete_elem()`.

## Control flow
For each map type, the test creates a map, confirms keyed update/delete operations fail, pushes `MAX_ENTRIES` values, verifies overflow behavior, peeks at the next value, drains entries with lookup-and-delete, and checks final empty-map errors. Expected pop order depends on queue FIFO versus stack LIFO behavior.

## Dependencies
Requires kernel support for queue and stack maps plus generic BPF map syscalls. `network_helpers.h` is included for shared test infrastructure but packet fixtures are not central here.

## Integration points
This file tests raw map API behavior directly without a BPF program. It integrates through `test_queue_stack_map()` and subtests for map type names.

## Risks
The test is sensitive to exact errno conventions for unsupported keyed operations and empty-map reads. Future kernel changes to queue/stack overflow semantics would require updates.

## Test/build signals
Pass requires map creation for both types, expected failures for invalid operations, successful fill/drain behavior, correct FIFO/LIFO values, and failure on empty lookup/pop.
