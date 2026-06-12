# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/core_kern_overflow.c

## Purpose
Runs a generated CO-RE kernel overflow test case.

## Important APIs/data structures
Uses the corresponding generated skeleton through `RUN_TESTS`, relying on the selftests harness for program enumeration, load, run, and assertion reporting.

## Control flow
The exported test entry delegates to generated skeleton tests. There is no custom userspace setup or teardown in this C file.

## Dependencies
Requires the generated overflow BPF object, CO-RE relocation support, and test runner macros.

## Integration points
Integrates BPF-side overflow relocation scenarios into the broader `prog_tests` binary.

## Risks
Source-level diagnosis is limited because the behavior is encoded in the generated BPF programs.

## Test/build signals
Passing signal is that the generated skeleton tests complete with the expected verifier/load outcomes.
