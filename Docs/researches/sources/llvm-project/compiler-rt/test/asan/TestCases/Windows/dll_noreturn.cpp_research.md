# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/dll_noreturn.cpp

## Purpose
This Windows AddressSanitizer test exercises `dll_noreturn.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `noreturn_f`, `test_function`.

## Control Flow
The lit script builds one or more shared-library/DLL variants and an executable host. Execution enters `noreturn_f`, `test_function`. FileCheck expects `AddressSanitizer`.

## Dependencies
C/C++ dependencies include `<process.h>`. lit dependencies include `%clang_cl_asan`, `FileCheck`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with shared library and dynamic loader integration, threading and TLS state, stack poisoning/unpoisoning and unwinding, Windows ASan runtime behavior. Shared object construction is part of the integration surface, so loader order and exported symbols matter.

## Risks
The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
3 RUN directive(s) compile or execute the test. FileCheck patterns assert `AddressSanitizer`.

## Source Evidence
- RUN directives: 3; first directive: `%clang_cl_asan %Od %p/dll_host.cpp %Fe%t`
- Representative checks: `AddressSanitizer: stack-buffer-underflow on address [[ADDR:0x[0-9a-f]+]]`, `WRITE of size 1 at [[ADDR]] thread T0`, `noreturn_f{{.*}}dll_noreturn.cpp:[[@LINE-4]]`, `test_function{{.*}}dll_noreturn.cpp`, `main{{.*}}dll_host.cpp`
