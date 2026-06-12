# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/uninit_stack.c

## Purpose
This wrapper runs BPF-side tests for uninitialized stack behavior.

## Important APIs/data structures
The only entry point is `test_uninit_stack()`, which invokes `RUN_TESTS(uninit_stack)` using the generated `uninit_stack.skel.h` skeleton.

## Control flow
There is no custom userspace setup. The selftest framework loads/runs the skeleton tests through the `RUN_TESTS` macro.

## Dependencies
Dependencies are `test_progs.h`, generated skeleton support, and verifier/runtime behavior encoded in the BPF-side `uninit_stack` programs.

## Integration points
This file is a thin integration point between the selftest runner and the generated uninitialized-stack skeleton.

## Risks
All substantive behavior is hidden in the BPF program source behind the skeleton. Userspace cannot distinguish subcase causes except through `RUN_TESTS` output.

## Test/build signals
Build requires `uninit_stack.skel.h`. Runtime pass/fail is entirely reported by `RUN_TESTS(uninit_stack)`.
