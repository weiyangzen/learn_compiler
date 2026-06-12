# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/async_stack_depth.c

## Purpose

`async_stack_depth.c` is a minimal wrapper that runs the `async_stack_depth` BPF skeleton tests. Its purpose is to delegate verifier/runtime coverage for asynchronous callback stack-depth behavior to the generated skeleton test runner.

## Important APIs and Data Structures

The file includes `async_stack_depth.skel.h` and calls `RUN_TESTS(async_stack_depth)`. There are no local data structures beyond the generated skeleton contract.

## Control flow

`test_async_stack_depth()` invokes `RUN_TESTS`, which opens, loads, attaches or runs skeleton-defined test programs according to selftest harness conventions.

## Dependencies

It depends on `test_progs.h`, generated skeleton support, and whatever BPF programs are compiled into `async_stack_depth.skel.h`.

## Integration points

The entry point registers this skeleton-backed test with the BPF prog-test runner. The real behavioral integration is between the skeleton macro and the BPF object's embedded test programs.

## Risks

Because this wrapper has no local assertions, failures depend entirely on the generated skeleton and BPF-side test definitions. Missing or stale skeleton generation would break build or test discovery.

## Test and Build Signals

Build success requires the generated skeleton header. Runtime success is `RUN_TESTS(async_stack_depth)` completing without harness failures or verifier/load errors.
