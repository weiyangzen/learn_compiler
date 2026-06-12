# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/preempt_lock.c

## Purpose
This minimal harness runs all skeleton-defined tests for BPF preemption-lock behavior.

## Important APIs/data structures
- `test_preempt_lock()` is the only entry point.
- Uses `RUN_TESTS(preempt_lock)` with `preempt_lock.skel.h`.

## Control flow
The selftest framework expands `RUN_TESTS` to open/load/execute the skeleton's declared test programs or subtests. There is no local setup beyond includes.

## Dependencies
Requires the generated `preempt_lock` skeleton, `test_progs.h`, and `network_helpers.h` for the broader RUN_TESTS conventions.

## Integration points
All substantive behavior is in the BPF-side skeleton and selftest macro machinery. This file is the registration shim that makes the test visible to `test_progs`.

## Risks
Because this file delegates completely, failures need investigation in the skeleton source or `RUN_TESTS` implementation. Local edits are unlikely unless the test framework naming changes.

## Test/build signals
Build succeeds only if `preempt_lock.skel.h` is generated. Runtime pass/fail is determined by `RUN_TESTS(preempt_lock)`.
