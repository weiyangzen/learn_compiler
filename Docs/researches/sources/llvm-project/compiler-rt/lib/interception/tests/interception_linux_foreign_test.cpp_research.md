# Research: sources/llvm-project/compiler-rt/lib/interception/tests/interception_linux_foreign_test.cpp

## Purpose

`interception_linux_foreign_test.cpp` validates that sanitizer interceptors can coexist with foreign interceptors on Linux. It defines external interceptor symbols that intentionally wrap sanitizer interceptor symbols.

## Important APIs and Data Structures

The file declares `isalnum`, `__interceptor_isalpha`, `___interceptor_isalnum`, and `___interceptor_islower`, plus shared counters `isalpha_called`, `isalnum_called`, and `islower_called`. It defines direct and optional indirect foreign interceptors for ctype-style functions.

## Control Flow

The direct `isalpha` foreign interceptor records a call and delegates to `__interceptor_isalpha`. When assembly trampolines are supported, `__interceptor_isalnum` delegates to the sanitizer's triple-underscore implementation, and `islower` creates a three-layer chain through both foreign and sanitizer interceptors. Tests assert counter values that prove call ordering.

## Dependencies

The test depends on GoogleTest, sanitizer assembly/internal definitions, Linux platform gating, and symbols defined in `interception_linux_test.cpp`.

## Integration Points

It is compiled into the interception unit test binary beside the sanitizer interceptor definitions. The test exercises the weak alias/trampoline protocol described in `interception.h`.

## Risks

The test relies on exact symbol names and weak/strong resolution behavior. It is meaningful only on Linux and partly gated by `ASM_INTERCEPTOR_TRAMPOLINE_SUPPORT`.

## Test/Build Signals

Signals include passing `ForeignInterception` tests with expected counter values `13` and `123`, demonstrating direct, indirect, and three-layer interceptor coexistence.
