# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/stacktrace_map.c

## Purpose
This file tests normal stack trace map collection and deletion. It verifies that stack ID hash maps and stack maps contain matching keys, that raw IP arrays match an auxiliary map, and that `bpf_map_lookup_and_delete_elem` removes a stack entry.

## Important APIs/data structures
The `stacktrace_map` skeleton exposes `control_map`, `stackid_hmap`, `stackmap`, `stack_amap`, and BSS `stack_id`. The harness uses `compare_map_keys`, `compare_stack_ips`, `bpf_map_lookup_and_delete_elem`, and `bpf_map_lookup_elem`.

## Control flow
The test loads and attaches the skeleton, sleeps to allow samples, writes to `control_map` to stop collection, compares key sets between maps both ways, compares IP arrays, deletes the target stack ID from `stackmap`, and asserts that a later lookup returns `-ENOENT`.

## Dependencies
Dependencies include the generated skeleton, stack map helper functions, kernel stack trace map support, and an attach point that runs during the sleep window.

## Integration points
This is the base stack map selftest used as a reference for raw tracepoint and skip variants. It integrates BPF map contents with generic comparison helpers.

## Risks
Timing is coarse because it sleeps for one second to collect samples. If the BPF program does not run during that interval, maps can be empty. Delete semantics depend on `stack_id` being populated by the BPF program.

## Test/build signals
Passing signals are successful skeleton attach, bidirectional map-key equivalence, matching stack IP arrays, successful lookup-and-delete, and failed lookup of the deleted key with `-ENOENT`.
