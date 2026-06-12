# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/interception-in-shared-lib-test.cpp

## Purpose
Check that memset() call from a shared library gets intercepted.

## Important APIs/Data Structures
Primary local definitions: `my_memset`, `main`. Important runtime/library calls and hooks: `memset`. Compile-time roles or feature flags: `SHARED_LIB`.

## Control Flow
Conditional compilation switches roles through `SHARED_LIB`. The lit script builds one or more shared-library/DLL variants and an executable host. Execution enters `my_memset`, `main`. A libc/interceptor call is made on an intentionally sensitive buffer or format path. FileCheck expects `stack-buffer-overflow`, `AddressSanitizer`, `ERROR`.

## Dependencies
C/C++ dependencies include `<stdio.h>`, `<string.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with ASan/libc interceptor dispatch, shared library and dynamic loader integration, threading and TLS state, stack poisoning/unpoisoning and unwinding, POSIX ASan runtime behavior. Shared object construction is part of the integration surface, so loader order and exported symbols matter.

## Risks
The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
5 RUN directive(s) compile or execute the test. FileCheck patterns assert `stack-buffer-overflow`, `AddressSanitizer`, `ERROR`.

## Source Evidence
- RUN directives: 5; first directive: `mkdir -p %t.dir && cd %t.dir`
- Representative checks: `{{.*ERROR: AddressSanitizer: stack-buffer-overflow}}`, `{{WRITE of size 11 at 0x.* thread T0}}`, `{{0x.* in my_memset .*interception-in-shared-lib-test.cpp:}}[[@LINE-10]]`
