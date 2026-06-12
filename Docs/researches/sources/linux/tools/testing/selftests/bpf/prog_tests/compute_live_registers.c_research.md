# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/compute_live_registers.c

## Purpose
Runs generated verifier tests for live-register computation behavior.

## Important APIs/data structures
Uses only `compute_live_registers.skel.h`, `test_progs.h`, and `RUN_TESTS(compute_live_registers)` through the exported test entry point.

## Control flow
`test_compute_live_registers` delegates all substantive execution to the skeleton test macro. The file itself has no manual setup, assertions, or cleanup beyond the generated test harness.

## Dependencies
Depends on the generated `compute_live_registers` BPF object and the selftests `RUN_TESTS` convention.

## Integration points
Integrates a BPF program collection into the test runner under one C entry point.

## Risks
Because behavior is entirely in the skeleton/BPF side, source-level signals here are limited; failures must be diagnosed from generated program load logs.

## Test/build signals
Passing signal is that all `compute_live_registers` skeleton tests load and run successfully.
