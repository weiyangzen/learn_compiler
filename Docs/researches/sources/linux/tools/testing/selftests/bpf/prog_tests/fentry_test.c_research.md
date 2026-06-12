# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/fentry_test.c

## Purpose
Validates fentry tracing programs and argument capture through generated skeleton tests.

## Important APIs/data structures
Uses `fentry_test` light or regular skeletons and expected BSS counters/argument slots.

## Control flow
The test loads and attaches fentry programs, triggers target functions, and checks that each fentry program ran and observed expected arguments or call counts.

## Dependencies
Requires fentry attach support, BTF target IDs, generated skeletons, and target functions available in the test environment.

## Integration points
Exercises tracing attach resolution from libbpf skeletons into kernel/BPF target functions.

## Risks
Target function signature changes can break argument assertions.

## Test/build signals
Success is expected counters and captured values for all fentry programs.
