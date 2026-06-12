# Research: sources/llvm-project/libcxxabi/test/noexception4.pass.cpp

## Purpose
Checks no-exceptions-safe query functions for current/uncaught exception state.

## Important APIs/Data Structures
Uses `__cxa_current_primary_exception`, `__cxa_uncaught_exception`, and `__cxa_uncaught_exceptions` declarations from `<cxxabi.h>`.

## Control Flow
`main` calls the query APIs in a no-exceptions build and asserts they report no active exception state.

## Dependencies
Direct includes/imports: cxxabi.h, exception, cassert. Lit annotations: REQUIRES: no-exceptions. Part of the listed libcxxabi test slice and integrated through LLVM lit naming conventions such as `.pass.cpp`, `.compile.pass.cpp`, or `.pass.sh.s`.

## Integration Points
For libcxxabi, this file connects to the ABI test suite through lit discovery and to runtime/compiler ABI entry points through its includes and test scenario.

## Risks
These APIs are often used defensively; they should remain callable even when throwing is disabled.

## Test/Build Signals
`REQUIRES: no-exceptions`; assertion failure indicates bad default state reporting.
