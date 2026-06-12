# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_prevent_map_lookup.c

## Purpose
This file verifies that `bpf_map_lookup_elem` cannot be used with map types where lookup is intentionally disallowed. It covers stack-trace maps and program-array maps.

## Important APIs/Data Structures
The source declares `map_stacktrace` as `BPF_MAP_TYPE_STACK_TRACE` and `map_prog2_socket` as `BPF_MAP_TYPE_PROG_ARRAY`. Programs use `SEC("perf_event")` and `SEC("socket")`, naked assembly, and `bpf_map_lookup_elem`.

## Control Flow
Each test builds a zero key on the stack, loads the restricted map pointer into `R1`, and calls `bpf_map_lookup_elem`. No runtime map result is used because verification should fail at helper argument validation.

## Dependencies
The fixture depends on verifier helper policy by map type, stack-key argument validation, and unprivileged rejection behavior for program arrays.

## Integration Points
It integrates with both perf-event and socket program types to show the restriction is tied to map type, not only the attach point. The selftest harness checks exact map-type numbers in diagnostics.

## Risks
Map type numeric values in diagnostics can make the test brittle if message formatting changes. If lookup policy for a map type changes, the test must be revisited rather than mechanically updated.

## Test/Build Signals
Expected failures are `cannot pass map_type 7 into func bpf_map_lookup_elem` for stack trace and `cannot pass map_type 3 into func bpf_map_lookup_elem` for program array.
