# Research: sources/llvm-project/libcxxabi/src/cxa_aux_runtime.cpp

## Purpose
Implements Itanium C++ ABI auxiliary runtime functions for throwing standard runtime exceptions from compiler-generated checks.

## Important APIs/Data Structures
Exports `__cxa_bad_cast`, `__cxa_bad_typeid`, and `__cxa_throw_bad_array_new_length` in namespace `__cxxabiv1` with C linkage.

## Control Flow
Each function either throws the corresponding standard exception (`std::bad_cast`, `std::bad_typeid`, or `std::bad_array_new_length`) when exceptions are enabled, or calls `std::terminate()` when libc++abi is built without exception support.

## Dependencies
Includes `cxxabi.h`, `<exception>`, `<new>`, and `<typeinfo>`.

## Integration Points
Compiler-generated code calls these APIs for invalid casts, null `typeid`, and invalid array new lengths. The declarations live in public `cxxabi.h`.

## Risks
No-exceptions builds intentionally terminate rather than emulate throwing. ABI visibility and noreturn behavior must match public declarations.

## Test/Build Signals
Runtime tests for bad cast/typeid/array-new behavior validate thrown exception types or termination behavior in no-exceptions configurations.
