# Research: sources/llvm-project/libcxxabi/test/noexception2.pass.cpp

## Purpose
Verifies no-exceptions builds terminate for `__cxa_decrement_exception_refcount`.

## Important APIs/Data Structures
Uses `<cxxabi.h>`, `<exception>`, and a custom terminate handler around `__cxa_decrement_exception_refcount`.

## Control Flow
The test installs `my_terminate`, calls the refcount-decrement ABI function, and treats terminate as success.

## Dependencies
Direct includes/imports: cxxabi.h, exception, cassert, stdlib.h. Lit annotations: UNSUPPORTED: c++03; REQUIRES: no-exceptions. Part of the listed libcxxabi test slice and integrated through LLVM lit naming conventions such as `.pass.cpp`, `.compile.pass.cpp`, or `.pass.sh.s`.

## Integration Points
For libcxxabi, this file connects to the ABI test suite through lit discovery and to runtime/compiler ABI entry points through its includes and test scenario.

## Risks
A no-exceptions runtime that attempts to process exception refcounts could dereference invalid exception storage.

## Test/Build Signals
`REQUIRES: no-exceptions`; pass is controlled termination, not normal return.
