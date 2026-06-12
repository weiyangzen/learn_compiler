# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/dll_malloc_uaf.cpp

## Purpose
This Windows AddressSanitizer test exercises `dll_malloc_uaf.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `test_function`. Important runtime/library calls and hooks: `malloc`, `free`.

## Control Flow
The lit script builds one or more shared-library/DLL variants and an executable host. Execution enters `test_function`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. FileCheck expects `heap-use-after-free`, `AddressSanitizer`.

## Dependencies
C/C++ dependencies include `<malloc.h>`. lit dependencies include `%clang_cl_asan`, `FileCheck`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with shared library and dynamic loader integration, threading and TLS state, allocation/deallocation diagnostics, Windows ASan runtime behavior, expected sanitizer report classification. Shared object construction is part of the integration surface, so loader order and exported symbols matter.

## Risks
The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
3 RUN directive(s) compile or execute the test. FileCheck patterns assert `heap-use-after-free`, `AddressSanitizer`.

## Source Evidence
- RUN directives: 3; first directive: `%clang_cl_asan %Od %p/dll_host.cpp %Fe%t`
- Representative checks: `AddressSanitizer: heap-use-after-free on address [[ADDR:0x[0-9a-f]+]]`, `WRITE of size 4 at [[ADDR]] thread T0`, `test_function {{.*}}dll_malloc_uaf.cpp:[[@LINE-3]]`, `main {{.*}}dll_host`, `[[ADDR]] is located 0 bytes inside of 42-byte region`
