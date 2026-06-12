# Research: sources/llvm-project/libcxxabi/test/uncaught_exception.pass.cpp

## Purpose
Verifies ABI compatibility for `__cxa_uncaught_exception()` during stack unwinding.

## Important APIs/Data Structures
Calls `__cxxabiv1::__cxa_uncaught_exception()` from the destructor of local `A` while an `int` exception is unwinding.

## Control Flow
`main` constructs `A`, throws `3`, and catches it. During unwinding, `A::~A` asserts that the ABI reports an uncaught exception.

## Dependencies
Direct includes/imports: cxxabi.h, cassert. Lit annotations: UNSUPPORTED: no-exceptions; XFAIL: using-built-library-before-llvm-19. Part of the listed libcxxabi test slice and integrated through LLVM lit naming conventions such as `.pass.cpp`, `.compile.pass.cpp`, or `.pass.sh.s`.

## Integration Points
For libcxxabi, this file connects to the ABI test suite through lit discovery and to runtime/compiler ABI entry points through its includes and test scenario.

## Risks
Although the standard no longer requires this legacy ABI function, existing binaries may still link to it. Re-export availability is version-sensitive.

## Test/Build Signals
Unsupported for `no-exceptions`; `XFAIL: using-built-library-before-llvm-19`; success is the destructor assertion passing during unwind.

