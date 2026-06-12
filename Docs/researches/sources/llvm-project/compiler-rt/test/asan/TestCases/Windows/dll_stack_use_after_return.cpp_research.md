# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/dll_stack_use_after_return.cpp

## Purpose
This Windows AddressSanitizer test exercises `dll_stack_use_after_return.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `foo`, `test_function`. Important runtime/library calls and hooks: `malloc`.

## Control Flow
The lit script builds one or more shared-library/DLL variants and an executable host. Execution enters `foo`, `test_function`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. FileCheck expects `stack-use-after-return`, `AddressSanitizer`.

## Dependencies
C/C++ dependencies include `<malloc.h>`. lit dependencies include `%clang_cl_asan`, `FileCheck`, `%run`. unsupported configurations are `msvc`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with shared library and dynamic loader integration, threading and TLS state, allocation/deallocation diagnostics, stack poisoning/unpoisoning and unwinding, Windows ASan runtime behavior. Shared object construction is part of the integration surface, so loader order and exported symbols matter.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
5 RUN directive(s) compile or execute the test. FileCheck patterns assert `stack-use-after-return`, `AddressSanitizer`. UNSUPPORTED gates: `msvc`.

## Source Evidence
- RUN directives: 5; first directive: `%clang_cl_asan %Od %p/dll_host.cpp %Fe%t`
- Representative checks: `AddressSanitizer: stack-use-after-return`, `WRITE of size 1 at [[ADDR:.*]] thread T0`, `test_function{{.*}}dll_stack_use_after_return.cpp:[[@LINE-3]]`, `main`, `Address [[ADDR]] is located in stack of thread T0 at offset [[OFFSET:.*]] in frame`
