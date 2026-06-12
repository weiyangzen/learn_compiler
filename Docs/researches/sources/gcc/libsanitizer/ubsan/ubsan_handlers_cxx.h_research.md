# Research: sources/gcc/libsanitizer/ubsan/ubsan_handlers_cxx.h

## Purpose
Declares the subset of UBSan handler ABI that is only relevant to C++ instrumented code, especially vptr cache misses and function-type mismatch handlers.

## Important APIs/Data Structures
- Key types: `DynamicTypeCacheMissData`, `FunctionTypeMismatchData`.
- Key macros/constants: `UBSAN_HANDLERS_CXX_H`.

## Control Flow
Like the main handler header, it is declarative. It publishes the exact metadata layout and exported entry points the compiler will reference for these C++-specific checks.

## Dependencies
Visible source dependencies: `"ubsan_value.h"`. Important compile/runtime gates: `UBSAN_HANDLERS_CXX_H`, `SANITIZER_INTERFACE_ATTRIBUTE`.

## Integration Points
This header pairs `ubsan_handlers_cxx.cpp` with compiler instrumentation and with the generic handler definitions from `ubsan_handlers.h`.

## Risks
ABI compatibility is again the main concern: these signatures must not drift from Clang’s expectations. Because the file is only linked into C++-using runtimes, breakage can hide until a C++-specific test exercises it.

## Test/Build Signals
The build signal is correct linkage of vptr and function-type mismatch runtimes in C++ mode. It is less relevant to pure C UBSan builds.
