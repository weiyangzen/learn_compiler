# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/cpu_mask.c

## Purpose
Validates libbpf CPU mask parsing and expansion behavior against expected boolean masks.

## Important APIs/data structures
Uses `bpf/libbpf_internal.h`, BTF include support, a local table of input mask strings and expected outputs, and `validate_mask` to compare boolean arrays.

## Control flow
`test_cpu_mask` iterates mask cases, invokes the libbpf CPU-mask parser for each string, and checks that each CPU position matches the expected compact representation.

## Dependencies
Depends on libbpf internal CPU mask helpers and the host CPU count constraints used by the parser.

## Integration points
Exercises a userspace libbpf utility that other BPF loaders rely on for CPU-affinity-like inputs.

## Risks
Uses internal libbpf API, so refactors can break the test without kernel behavior changes.

## Test/build signals
Success is exact per-case mask comparison and no parse errors for valid cases.
