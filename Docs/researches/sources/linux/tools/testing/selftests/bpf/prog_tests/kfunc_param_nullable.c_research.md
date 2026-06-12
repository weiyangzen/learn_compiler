# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/kfunc_param_nullable.c

## Purpose
Runs generated tests for nullable kfunc parameter handling. This wrapper is intentionally minimal because the tested nullable and non-nullable parameter cases live in the generated skeleton and BPF-side source.

## Important APIs/Data Structures
Uses `test_kfunc_param_nullable.skel.h` and `RUN_TESTS()`. The skeleton packages programs that exercise nullable kfunc parameter metadata, along with generated expectations for load success or verifier rejection.

## Control Flow
The wrapper calls `RUN_TESTS(test_kfunc_param_nullable)`, delegating case discovery and assertions to the generated skeleton and selftest framework. No local maps, links, or manual attach steps are created in the C driver.

## Dependencies
Requires the corresponding BPF test object and kernel kfunc nullable-parameter verifier support. It also relies on BTF kfunc declarations carrying the expected nullability annotations so the verifier can enforce pointer argument constraints.

## Integration Points
Adds nullable kfunc parameter coverage to the prog_tests runner. It integrates a generated verifier suite into the same test binary as larger hand-written BPF runtime tests.

## Risks
No local setup or assertions exist in this file, so all substantive behavior depends on the BPF-side test definitions. If nullability annotation syntax or verifier error text changes, generated expectations may need updates while this wrapper remains structurally unchanged.

## Test/Build Signals
Passing signal is successful completion of all generated nullable-parameter cases. A passing run means nullable parameter cases were accepted and non-nullable misuse cases were rejected according to their generated annotations.
