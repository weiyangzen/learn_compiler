# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/dll_poison_unpoison.cpp

## Purpose
This Windows AddressSanitizer test exercises `dll_poison_unpoison.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `should_not_crash`, `should_crash`, `test_function`. Important runtime/library calls and hooks: `__asan`, `__asan_poison_memory_region`, `__asan_unpoison_memory_region`.

## Control Flow
The lit script builds one or more shared-library/DLL variants and an executable host. Execution enters `should_not_crash`, `should_crash`, `test_function`. FileCheck expects `AddressSanitizer`, `use-after-poison`.

## Dependencies
C/C++ dependencies include `<sanitizer/asan_interface.h>`. lit dependencies include `%clang_cl_asan`, `FileCheck`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with shared library and dynamic loader integration, threading and TLS state, stack poisoning/unpoisoning and unwinding, Windows ASan runtime behavior. Shared object construction is part of the integration surface, so loader order and exported symbols matter.

## Risks
The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
3 RUN directive(s) compile or execute the test. FileCheck patterns assert `AddressSanitizer`, `use-after-poison`.

## Source Evidence
- RUN directives: 3; first directive: `%clang_cl_asan %Od %p/dll_host.cpp %Fe%t`
- Representative checks: `AddressSanitizer: use-after-poison on address [[ADDR:0x[0-9a-f]+]]`, `WRITE of size 1 at [[ADDR]] thread T0`, `should_crash{{.*[\\/]}}dll_poison_unpoison.cpp`, `test_function{{.*[\\/]}}dll_poison_unpoison.cpp:[[@LINE-4]]`, `main`
