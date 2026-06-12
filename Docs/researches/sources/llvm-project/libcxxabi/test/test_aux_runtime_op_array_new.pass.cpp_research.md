# Research: sources/llvm-project/libcxxabi/test/test_aux_runtime_op_array_new.pass.cpp

## Purpose
Tests the ABI helper that throws `std::bad_array_new_length` for invalid array-new lengths.

## Important APIs/Data Structures
Calls `__cxxabiv1::__cxa_throw_bad_array_new_length()` directly and catches `std::bad_array_new_length` from `<new>`.

## Control Flow
`bad_array_new_length_test()` invokes the helper inside a try block and returns true only when the standard exception type is caught; `main` maps failure to exit code 1.

## Dependencies
Direct includes/imports: cxxabi.h, new. Lit annotations: UNSUPPORTED: no-exceptions; XFAIL: using-built-library-before-llvm-9. Part of the listed libcxxabi test slice and integrated through LLVM lit naming conventions such as `.pass.cpp`, `.compile.pass.cpp`, or `.pass.sh.s`.

## Integration Points
For libcxxabi, this file connects to the ABI test suite through lit discovery and to runtime/compiler ABI entry points through its includes and test scenario.

## Risks
The test bypasses compiler codegen because Clang historically did not emit this helper for the desired case. Re-export availability is also version-sensitive.

## Test/Build Signals
Unsupported for `no-exceptions`; `XFAIL: using-built-library-before-llvm-9`; success is catching `std::bad_array_new_length`.

