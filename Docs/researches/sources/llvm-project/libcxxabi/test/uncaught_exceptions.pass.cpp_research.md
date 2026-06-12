# Research: sources/llvm-project/libcxxabi/test/uncaught_exceptions.pass.cpp

## Purpose
Verifies ABI compatibility for `__cxa_uncaught_exceptions()` count reporting during stack unwinding.

## Important APIs/Data Structures
Defines `A` with an expected count and calls `__cxxabiv1::__cxa_uncaught_exceptions()` in its destructor.

## Control Flow
`main` constructs `A a(1)`, throws `3`, and catches it. The destructor runs during unwind and asserts the active uncaught-exception count is exactly one.

## Dependencies
Direct includes/imports: cxxabi.h, cassert. Lit annotations: UNSUPPORTED: no-exceptions; XFAIL: using-built-library-before-llvm-9. Part of the listed libcxxabi test slice and integrated through LLVM lit naming conventions such as `.pass.cpp`, `.compile.pass.cpp`, or `.pass.sh.s`.

## Integration Points
For libcxxabi, this file connects to the ABI test suite through lit discovery and to runtime/compiler ABI entry points through its includes and test scenario.

## Risks
Off-by-one exception counts affect RAII utilities and scope guards that distinguish normal exit from unwinding. Re-export availability is version-sensitive.

## Test/Build Signals
Unsupported for `no-exceptions`; `XFAIL: using-built-library-before-llvm-9`; success is observing count 1 during unwind.

