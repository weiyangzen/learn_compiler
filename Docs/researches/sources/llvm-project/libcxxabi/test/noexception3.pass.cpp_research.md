# Research: sources/llvm-project/libcxxabi/test/noexception3.pass.cpp

## Purpose
Verifies no-exceptions builds terminate for `__cxa_rethrow_primary_exception`.

## Important APIs/Data Structures
Calls `__cxxabiv1::__cxa_rethrow_primary_exception` under a custom terminate handler.

## Control Flow
`main` invokes the rethrow ABI entry point where exception support is absent; expected behavior is immediate termination.

## Dependencies
Direct includes/imports: cxxabi.h, exception, cassert, stdlib.h. Lit annotations: UNSUPPORTED: c++03; REQUIRES: no-exceptions. Part of the listed libcxxabi test slice and integrated through LLVM lit naming conventions such as `.pass.cpp`, `.compile.pass.cpp`, or `.pass.sh.s`.

## Integration Points
For libcxxabi, this file connects to the ABI test suite through lit discovery and to runtime/compiler ABI entry points through its includes and test scenario.

## Risks
Rethrow support cannot be meaningful without exceptions. Silent return would hide a runtime configuration error.

## Test/Build Signals
`REQUIRES: no-exceptions`; success is exiting from the terminate handler.
