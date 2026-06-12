# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/odr-vtable.cpp

## Purpose
/ Not using private alias or enabling ODR indicator can detect ODR issues. / By default we can detect ODR issues in vtables.

## Important APIs/Data Structures
Primary local definitions: `XYZ::foo`, `main`, `XYZ`. Compile-time roles or feature flags: `BUILD_SO1`, `BUILD_SO2`.

## Control Flow
Conditional compilation switches roles through `BUILD_SO1`, `BUILD_SO2`. The lit script builds one or more shared-library/DLL variants and an executable host. Execution enters `XYZ::foo`, `main`, `XYZ`. FileCheck expects `AddressSanitizer`.

## Dependencies
lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`. requires `shared_cxxabi`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with global ODR violation registration, shared library and dynamic loader integration, allocation/deallocation diagnostics, Linux-specific ASan runtime behavior. Shared object construction is part of the integration surface, so loader order and exported symbols matter.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Diagnostic text and stack/coverage output are sensitive to unwind mode, symbolization, and optimization level; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
11 RUN directive(s) compile or execute the test. FileCheck patterns assert `AddressSanitizer`. REQUIRES gates: `shared_cxxabi`.

## Source Evidence
- RUN directives: 11; first directive: `mkdir -p %t.dir && cd %t.dir`
- Representative checks: `AddressSanitizer: odr-violation`, `'vtable for XYZ'`, `'vtable for XYZ'`
