# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/mem_rdonly_untrusted.c

## Purpose
Runs verifier/runtime tests for read-only untrusted memory handling from the `mem_rdonly_untrusted` BPF skeleton.

## Important APIs/data structures
Uses `mem_rdonly_untrusted.skel.h` and `RUN_TESTS(mem_rdonly_untrusted)`.

## Control flow
`test_mem_rdonly_untrusted()` delegates all work to the generated skeleton test runner.

## Dependencies
Depends on the companion BPF object and generated skeleton. Host-side code only needs `test_progs.h`.

## Integration points
Provides the selftest entry point for BPF verifier coverage around read-only untrusted memory.

## Risks
All substantive cases are encoded in the BPF object, so the host harness gives limited failure localization.

## Test/build signals
A pass is successful completion of all generated `mem_rdonly_untrusted` tests.
