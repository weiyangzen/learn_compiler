# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/dll_null_deref.cpp

## Purpose
This Windows AddressSanitizer test exercises `dll_null_deref.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `NullDeref`, `test_function`.

## Control Flow
The lit script builds one or more shared-library/DLL variants and an executable host. Execution enters `NullDeref`, `test_function`. FileCheck expects `AddressSanitizer`, `ERROR`.

## Dependencies
C/C++ dependencies include `"../defines.h"`. lit dependencies include `%clang_cl_asan`, `FileCheck`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with shared library and dynamic loader integration, Windows ASan runtime behavior. Shared object construction is part of the integration surface, so loader order and exported symbols matter.

## Risks
The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
3 RUN directive(s) compile or execute the test. FileCheck patterns assert `AddressSanitizer`, `ERROR`.

## Source Evidence
- RUN directives: 3; first directive: `%clang_cl_asan %Od %p/dll_host.cpp %Fe%t`
- Representative checks: `ERROR: AddressSanitizer: access-violation on unknown address`, `{{0x0*000.. .*pc 0x.*}}`, `{{    #1 0x.* in test_function .*\dll_null_deref.cpp:}}[[@LINE-1]]`, `AddressSanitizer can not provide additional info.`
