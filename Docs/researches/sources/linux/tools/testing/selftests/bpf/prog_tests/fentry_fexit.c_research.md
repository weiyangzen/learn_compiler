# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/fentry_fexit.c

## Purpose
Tests combined fentry and fexit tracing program behavior.

## Important APIs/data structures
Uses the generated `fentry_fexit` skeleton and BPF-side counters or output fields updated by entry and exit programs.

## Control flow
The test opens/loads the skeleton, attaches fentry/fexit programs to their targets, triggers the target function path, and verifies entry/exit observations before cleanup.

## Dependencies
Requires BTF-enabled tracing attach support, target kernel/BPF symbols, and generated skeleton.

## Integration points
Connects fentry and fexit attachment mechanisms in one test-runner entry.

## Risks
Attach target availability depends on kernel BTF and symbol compatibility.

## Test/build signals
Success is clean attach and expected entry/exit BPF-side state.
