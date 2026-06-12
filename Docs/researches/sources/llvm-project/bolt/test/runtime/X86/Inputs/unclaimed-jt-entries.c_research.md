# Research: sources/llvm-project/bolt/test/runtime/X86/Inputs/unclaimed-jt-entries.c

## Purpose
This small C harness calls an externally defined `func` with a numeric argument, intended for jump-table tests with unclaimed entries.

## Important APIs and Data Structures
Important APIs are `func(long long Input)` and `main()`, which parses `argv[1]` with `atoi` and prints `func(arg)`.

## Control Flow
Parent tests supply or generate the implementation of `func`, usually with jump-table assembly. This harness provides stable argument parsing and output.

## Dependencies
It depends on stdio, stdlib, and the parent-linked `func` definition.

## Integration Points
It integrates with BOLT jump-table tests that separate driver code from reduced assembly/function bodies.

## Risks
If the signature or output format changes, parent tests that compare runtime output or symbol calls can fail.

## Test/Build Signals
Signals come from parent tests running the linked binary and validating `func` behavior after BOLT rewriting.
