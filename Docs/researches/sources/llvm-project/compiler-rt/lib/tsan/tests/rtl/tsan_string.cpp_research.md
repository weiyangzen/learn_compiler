# Research: sources/llvm-project/compiler-rt/lib/tsan/tests/rtl/tsan_string.cpp

## Purpose
This file tests TSan handling of intercepted string/memory functions, especially `memcpy` and `memset`, including races and stack accesses.

## Important APIs/data structures
It uses the `ThreadSanitizer` fixture, `ScopedThread`, `MemLoc`, and C library `memcpy`/`memset`.

## Control flow
Tests perform memory copies and sets from main and helper threads. Non-racing cases synchronize or access stack-local memory safely, while expected-race cases perform conflicting operations around copied/set ranges.

## Dependencies
It depends on `tsan_test_util.h`, gtest, and `<string.h>`.

## Integration points
The tests exercise libc interceptor instrumentation, range access event tracing, shadow updates, and race report generation for bulk memory operations.

## Risks
Bulk operations may be split internally; tests must align expected reports with TSan's range handling. Stack cases depend on correct stack/TLS location recognition and suppression of benign stack-local operations.

## Test/build signals
Passing string RTL tests indicates memory-function interceptors report and suppress races correctly for copied and initialized ranges.
