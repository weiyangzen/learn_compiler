# Research: sources/llvm-project/compiler-rt/lib/tsan/tests/rtl/tsan_bench.cpp

## Purpose
This file contains disabled GoogleTest benchmarks for TSan instrumentation overhead on memory operations, function calls, and mutex operations.

## Important APIs/data structures
It uses `Benchmark<T, __tsan_mop>`, `ScopedThread`, `UserMutex`, `MemLoc`, and TSan interface functions such as `__tsan_read*`, `__tsan_write*`, `__tsan_func_entry`, and `__tsan_func_exit`.

## Control flow
Each disabled test loops many times over a selected instrumentation operation. The function-call benchmark repeatedly enters and exits a synthetic frame. The mutex benchmark repeatedly locks and unlocks a local user mutex.

## Dependencies
It depends on `tsan_test_util.h`, `tsan_interface.h`, `tsan_defs.h`, gtest, and integer types.

## Integration points
The file is part of `TsanRtlTest` but benchmarks are disabled by default through `DISABLED_BENCH` names. Developers can enable them manually to compare runtime overhead.

## Risks
Benchmarks are not correctness tests and can become stale if instrumentation APIs change. Large iteration counts can slow local test runs if enabled accidentally.

## Test/build signals
Default gtest runs should skip these tests. Compilation still validates that the TSan interface functions and helper types remain available.
