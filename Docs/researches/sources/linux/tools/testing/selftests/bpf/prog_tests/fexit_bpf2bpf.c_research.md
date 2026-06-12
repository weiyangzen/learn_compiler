# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/fexit_bpf2bpf.c

## Purpose
Tests fexit/fentry attachment to BPF subprograms and BPF-to-BPF call targets, including extension and failure variants.

## Important APIs/data structures
Uses several generated skeletons for target, fexit, fentry, and failure cases. Key APIs include skeleton load/attach, `bpf_program__set_attach_target`, direct program test runs, and BSS counters/return values.

## Control flow
The harness loads target BPF programs, attaches tracing programs to BPF functions, executes target programs through test-run options, and checks tracing side effects. It also runs negative cases where attach or load should fail.

## Dependencies
Requires BPF trampoline support for BPF program targets, BTF for BPF functions, generated skeletons, and verifier support for BPF-to-BPF tracing.

## Integration points
Validates tracing of BPF programs rather than only kernel functions.

## Risks
BPF function naming and BTF emission are tightly coupled to compiler and skeleton generation.

## Test/build signals
Success is expected target return values, tracing counters, and expected failures for invalid attach cases.
