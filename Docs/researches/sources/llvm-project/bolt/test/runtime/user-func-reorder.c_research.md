# Research: sources/llvm-project/bolt/test/runtime/user-func-reorder.c

## Purpose
This runtime test verifies BOLT user-provided function ordering and hot text boundary symbol updates, with and without `--hugify`.

## Important APIs/data structures
The C program defines `foo`, recursive `fib`, `bar`, and `main`. The test depends on an external function order file selecting `main` then `fib`.

## Control flow
`main` prints `fib(argc)`, so passing three user arguments produces `fib(4) = 3`.

## Dependencies
It requires `system-linux`, `bolt-runtime`, `%clang`, `llvm-bolt`, `llvm-nm`, and `FileCheck`.

## Integration points
The test exercises `--reorder-functions=user`, `--function-order`, hot-section symbols, and optional hugify runtime insertion.

## Risks
Incorrect function order application can move `__hot_start`/`__hot_end` around the wrong functions or disturb recursive calls. Hugify adds additional runtime symbol ordering constraints.

## Test/build signals
`llvm-nm` must show `main` followed by `fib` between hot markers, and both optimized binaries must print `fib(4) = 3`.
