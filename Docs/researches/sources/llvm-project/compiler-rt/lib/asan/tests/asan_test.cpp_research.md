# Research: sources/llvm-project/compiler-rt/lib/asan/tests/asan_test.cpp

## Purpose
This is the main ASan gtest coverage file. It exercises allocator behavior, use-after-free, stack and global redzones, signal handling, longjmp and exceptions, thread behavior, IO interceptors, alignment APIs, mismatch diagnostics, and assorted platform-specific cases.

## Important APIs/Data Structures
Important helpers include `RightOOBErrorMessage`, `LeftOOBErrorMessage`, `MallocAndMemsetString`, `TestLargeMalloc`, `MemalignRun`, stack-frame templates, thread worker functions, mismatch message builders, and signal/longjmp handlers. The file uses many ASan test utility macros such as `EXPECT_DEATH`, `Ident`, `NOINLINE`, and platform feature macros.

## Control Flow
The tests progress from basic feature and allocator checks through death tests for invalid frees, double frees, stack/global overflows, and use-after-free. Later sections cover longjmp cleanup, C++ exceptions, thread stack reuse, IO reads into poisoned memory, thread names, shadow gaps, global metadata reports, stack reuse stress, pthread exit, `mlock`, large struct copies, `no_sanitize_address`, allocation/deallocation mismatch, and several disabled demo or stress tests.

## Dependencies
It depends on `asan_test_utils.h`, gtest, libc allocation and IO APIs, pthreads, signals, optional SSE intrinsics, exception support, and platform-specific locale/snprintf APIs.

## Integration Points
This file is part of `ASAN_INST_TEST_SOURCES` and supplies shared helper definitions declared by `asan_test_utils.h`. It relies on `asan_globals_test.cpp` for global symbols and on CMake-provided macros such as `ASAN_HAS_EXCEPTIONS`.

## Risks
The file is broad and platform-conditional, so changes can regress only selected targets. Several disabled tests are intentionally expensive or demonstrative. Death-test report matching is sensitive to ASan wording, allocator layout, and symbolization settings.

## Test/Build Signals
Passing this file is a high-value signal that compiler ASan instrumentation and runtime interceptors work together across heap, stack, globals, threading, and diagnostics.
