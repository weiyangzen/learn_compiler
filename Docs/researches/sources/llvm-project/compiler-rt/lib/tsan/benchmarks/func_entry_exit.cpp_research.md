# Research: sources/llvm-project/compiler-rt/lib/tsan/benchmarks/func_entry_exit.cpp

## Purpose
Synthetic benchmark focused on the overhead of TSan function entry and exit instrumentation.

## Important APIs/Data Structures
The only functions are `main`, `foo`, and `bar`, with `foo`/`bar` marked `noinline` to preserve call structure.

## Control Flow
`main` calls `foo(false)` about 2^30 times; the unlikely branch prevents recursive work while still creating a call boundary that instrumentation must process.

## Dependencies
Depends on pthreads/libc and a compiler that can build the benchmark with or without `-fsanitize=thread`.

## Integration Points
Used as a microbenchmark for `__tsan_func_entry`/`__tsan_func_exit` hot paths and for validating codegen/performance changes.

## Risks
The benchmark is intentionally artificial and can be distorted by optimizer behavior if noinline or volatile repeat setup changes.

## Test/Build Signals
Build/run signal is elapsed time under native and TSan builds; it is referenced by analysis checks for hot runtime efficiency.
