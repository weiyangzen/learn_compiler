# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/verifier_kfunc_prog_types.c

## Purpose
Runs the verifier kfunc program-type compatibility suite from its generated skeleton. This file is the user-space entry point for BPF-side cases that encode which kfunc uses should be accepted or rejected for different program types.

## Important APIs/Data Structures
Uses `verifier_kfunc_prog_types.skel.h` and `RUN_TESTS(verifier_kfunc_prog_types)`. The important test metadata is embedded in the generated skeleton and companion BPF annotations rather than in local C data structures.

## Control Flow
`test_verifier_kfunc_prog_types()` delegates all subtest loading and assertion handling to the standard `RUN_TESTS` macro.

## Dependencies
Depends on `test_progs.h`, the generated verifier kfunc skeleton, the common `RUN_TESTS` loader path, and kernel verifier/kfunc metadata support.

## Integration Points
Connects kfunc program-type verifier cases into the selftest runner with a small wrapper function. It gives the broader prog_tests harness a stable symbol while leaving detailed verifier expectations in the BPF object.

## Risks
Any risk is concentrated in the generated skeleton and kernel kfunc availability. This wrapper can fail if the skeleton name or test runner macro contract changes, and runtime failures usually indicate verifier policy changes rather than user-space logic bugs.

## Test/Build Signals
Passing is determined by all `verifier_kfunc_prog_types` subtests completing through `RUN_TESTS`. Build signal is successful generation and inclusion of `verifier_kfunc_prog_types.skel.h`.
