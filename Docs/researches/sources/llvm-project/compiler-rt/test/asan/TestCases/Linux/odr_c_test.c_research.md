# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/odr_c_test.c

## Purpose
Test that we can properly report an ODR violation between an instrumented global and a non-instrumented global if not using private aliases. Unaligned accesses don't work on strict-alignment targets like SPARC.

## Important APIs/Data Structures
Primary local definitions: `main`. Compile-time roles or feature flags: `FILE1`, `FILE2`.

## Control Flow
Conditional compilation switches roles through `FILE1`, `FILE2`. The lit script builds one or more shared-library/DLL variants and an executable host. Execution enters `main`. FileCheck expects `AddressSanitizer`, `ODR violation`, `ERROR`.

## Dependencies
lit dependencies include `%clang_asan`, `FileCheck`, `%run`. unsupported configurations are `sparc-target-arch`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with global ODR violation registration, shared library and dynamic loader integration, Linux-specific ASan runtime behavior. Shared object construction is part of the integration surface, so loader order and exported symbols matter.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
8 RUN directive(s) compile or execute the test. FileCheck patterns assert `AddressSanitizer`, `ERROR`. UNSUPPORTED gates: `sparc-target-arch`.

## Source Evidence
- RUN directives: 8; first directive: `mkdir -p %t.dir && cd %t.dir`
- Representative checks: `The following global variable is not properly aligned.`, `ERROR: AddressSanitizer: odr-violation`
