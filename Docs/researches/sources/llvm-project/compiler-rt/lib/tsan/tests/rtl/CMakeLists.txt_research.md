# Research: sources/llvm-project/compiler-rt/lib/tsan/tests/rtl/CMakeLists.txt

## Purpose
This CMake file lists ThreadSanitizer runtime-level tests and registers them as `TsanRtlTest`.

## Important APIs/data structures
It defines `TSAN_RTL_TEST_SOURCES` and `TSAN_RTL_TEST_HEADERS`, then invokes `add_tsan_unittest(TsanRtlTest ...)`.

## Control flow
The base source list includes memory-operation, mutex, POSIX, string, test-main, benchmark, and thread tests. On UNIX it appends the POSIX test utility implementation. The parent macro handles architecture-specific test generation.

## Dependencies
It depends on the parent `add_tsan_unittest` macro, gtest, TSan runtime headers, and POSIX support for the UNIX-only utility file.

## Integration points
The listed sources form the runtime behavior test binary, using helpers from `tsan_test_util.h` and linking through the parent configuration.

## Risks
The source list must stay aligned with helper implementations; omitting `tsan_test_util_posix.cpp` on UNIX would leave helper symbols unresolved. Platform guards need to match source-level POSIX assumptions.

## Test/build signals
Successful generation of `TsanRtlTest-<arch>-Test` targets and linking of all helper symbols is the primary signal.
