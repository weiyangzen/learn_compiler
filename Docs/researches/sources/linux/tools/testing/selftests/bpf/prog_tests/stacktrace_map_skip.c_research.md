# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/stacktrace_map_skip.c

## Purpose
This file tests stack trace collection with skipped frames. It verifies that a reduced two-frame stack depth matches between stack maps and that the BPF-side skip validation did not fail.

## Important APIs/data structures
The `stacktrace_map_skip` skeleton exposes `stackid_hmap`, `stackmap`, `stack_amap`, BSS `pid`, `control`, and `failed`. The constant `TEST_STACK_DEPTH` is 2, and helpers `compare_map_keys` and `compare_stack_ips` perform validation.

## Control flow
The test loads the skeleton, obtains map FDs, stores the current PID in BSS, attaches the BPF program, sleeps for collection, disables collection by setting BSS `control`, compares map keys both ways, compares two-frame IP arrays, and asserts that BSS `failed` remains zero.

## Dependencies
Dependencies include the generated skeleton, stack map helpers, BPF stack skip support, and an attach point that runs while the process sleeps.

## Integration points
This variant integrates stacktrace map validation with BPF-side frame-skip checks through BSS status. It complements the full-depth stacktrace map tests.

## Risks
The fixed depth of two frames must match the companion BPF program's skip behavior. Timing can leave no samples if the attach point does not fire. PID filtering must prevent unrelated stack samples.

## Test/build signals
Passing signals are successful map FD discovery, attach success, bidirectional key equivalence, two-frame IP equivalence, and `failed == 0`.
