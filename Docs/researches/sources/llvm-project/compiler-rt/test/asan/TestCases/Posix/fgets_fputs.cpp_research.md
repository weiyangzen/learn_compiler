# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/fgets_fputs.cpp

## Purpose
This POSIX AddressSanitizer test exercises `fgets_fputs.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `test_fgets`, `test_fputs`, `test_puts`, `main`. Important runtime/library calls and hooks: `free`, `strdup`, `fopen`, `fgets`, `fputs`, `__interceptor`.

## Control Flow
Execution enters `test_fgets`, `test_fputs`, `test_puts`, `main`. A libc/interceptor call is made on an intentionally sensitive buffer or format path. FileCheck expects `heap-use-after-free`, `stack-buffer-overflow`, `AddressSanitizer`, `ERROR`.

## Dependencies
C/C++ dependencies include `<assert.h>`, `<stdio.h>`, `<stdlib.h>`, `<string.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with ASan/libc interceptor dispatch, allocation/deallocation diagnostics, stack poisoning/unpoisoning and unwinding, POSIX ASan runtime behavior, expected sanitizer report classification.

## Risks
The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
4 RUN directive(s) compile or execute the test. FileCheck patterns assert `heap-use-after-free`, `stack-buffer-overflow`, `AddressSanitizer`, `ERROR`.

## Source Evidence
- RUN directives: 4; first directive: `%clangxx_asan -g %s -o %t`
- Representative checks: `{{.*ERROR: AddressSanitizer: stack-buffer-overflow}}`, `#{{.*}} in {{(wrap_|__interceptor_)?}}fgets`, `{{.*ERROR: AddressSanitizer: stack-buffer-overflow}}`, `#{{.*}} in {{(wrap_|__interceptor_)?}}fputs`, `{{.*ERROR: AddressSanitizer: heap-use-after-free}}`
