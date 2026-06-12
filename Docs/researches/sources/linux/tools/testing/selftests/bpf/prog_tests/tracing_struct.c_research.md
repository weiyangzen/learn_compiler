# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/tracing_struct.c

## Purpose
This file validates BPF tracing argument decoding for structs, unions, return values, register views, and functions with many arguments.

## Important APIs/data structures
The entry point is `test_tracing_struct()`, dispatching `test_struct_args()`, `test_struct_many_args()`, and `test_union_args()`. It uses generated `tracing_struct.skel.h` and `tracing_struct_many_args.skel.h`, BSS fields populated by BPF programs, and `trigger_module_test_read()` to invoke kernel test-module functions.

## Control flow
Each subtest opens and loads its skeleton, attaches tracing programs, triggers the test module read path, and asserts BSS values. `test_struct_args()` checks multiple struct argument placements, register captures, and returns. `test_struct_many_args()` validates arguments beyond simple register-only cases. `test_union_args()` checks union field interpretation.

## Dependencies
Dependencies include the BPF test module, generated skeletons, tracing/BTF support, and `trigger_module_test_read()` from the selftest framework.

## Integration points
The file integrates with kernel test-module functions that provide known argument values. The generated BPF programs record observed arguments into BSS, and userspace validates the ABI contract.

## Risks
The assertions are architecture/ABI-sensitive through the BPF program and test module contract. Missing test module support or changed fixture values will cause failures. BSS field naming encodes individual target cases, so BPF-side changes require synchronized userspace assertions.

## Test/build signals
Pass requires successful skeleton load/attach, successful module trigger, and exact expected BSS values for all struct, many-argument, and union subtests.
