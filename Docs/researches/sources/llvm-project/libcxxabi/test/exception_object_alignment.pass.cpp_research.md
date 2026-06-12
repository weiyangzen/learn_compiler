# Research: sources/llvm-project/libcxxabi/test/exception_object_alignment.pass.cpp

## Purpose
Verifies that `__cxa_allocate_exception` returns memory aligned to the target default exception-object alignment.

## Important APIs/Data Structures
Calls `__cxxabiv1::__cxa_allocate_exception`, checks the pointer with integer modulus and ABI alignment constants from `<__cxxabi_config.h>`, then releases storage through the ABI path.

## Control Flow
Allocate a 16-byte exception object, compute alignment against the expected ABI boundary, assert the result, and clean up.

## Dependencies
Direct includes/imports: cassert, cstdint, cxxabi.h, type_traits, __cxxabi_config.h. Lit annotations: UNSUPPORTED: no-exceptions. Part of the listed libcxxabi test slice and integrated through LLVM lit naming conventions such as `.pass.cpp`, `.compile.pass.cpp`, or `.pass.sh.s`.

## Integration Points
For libcxxabi, this file connects to the ABI test suite through lit discovery and to runtime/compiler ABI entry points through its includes and test scenario.

## Risks
Alignment requirements vary by target and ABI configuration. This test can expose mismatches between libc++abi allocation headers and compiler assumptions.

## Test/Build Signals
Marked `UNSUPPORTED: no-exceptions`; assertion failure indicates allocator/header alignment drift.
