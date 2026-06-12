# Research: sources/llvm-project/libcxxabi/test/noexception1.pass.cpp

## Purpose
Verifies no-exceptions builds terminate when `__cxa_increment_exception_refcount` is used with unsupported exception machinery.

## Important APIs/Data Structures
Calls the libc++abi exception-refcount API from `<cxxabi.h>` after installing `my_terminate` as the terminate handler.

## Control Flow
`main` sets the terminate handler, invokes the ABI function in a no-exceptions configuration, and expects the handler to exit successfully.

## Dependencies
Direct includes/imports: cxxabi.h, exception, cassert, stdlib.h. Lit annotations: UNSUPPORTED: c++03; REQUIRES: no-exceptions. Part of the listed libcxxabi test slice and integrated through LLVM lit naming conventions such as `.pass.cpp`, `.compile.pass.cpp`, or `.pass.sh.s`.

## Integration Points
For libcxxabi, this file connects to the ABI test suite through lit discovery and to runtime/compiler ABI entry points through its includes and test scenario.

## Risks
No-exceptions runtimes must fail predictably for exception-only ABI entry points; returning normally would expose unusable state.

## Test/Build Signals
`REQUIRES: no-exceptions`, unsupported C++03; success is process exit through `my_terminate`.
