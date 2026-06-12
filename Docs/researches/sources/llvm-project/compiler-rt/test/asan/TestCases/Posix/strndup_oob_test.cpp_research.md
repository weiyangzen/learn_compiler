# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/strndup_oob_test.cpp

## Purpose
When built as C on Linux, strndup is transformed to __strndup. Unwind problem on arm: "main" is missing from the allocation stack trace.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `strndup`.

## Control Flow
Execution enters `main`. A libc/interceptor call is made on an intentionally sensitive buffer or format path. FileCheck expects `heap-buffer-overflow`, `AddressSanitizer`.

## Dependencies
C/C++ dependencies include `<string.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`. unsupported configurations are `target={{.*windows-msvc.*}},target=s390{{.*}},target=arm{{.*}} && !fast-unwinder-works`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with threading and TLS state, allocation/deallocation diagnostics, stack poisoning/unpoisoning and unwinding, POSIX ASan runtime behavior, expected sanitizer report classification.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
5 RUN directive(s) compile or execute the test. FileCheck patterns assert `heap-buffer-overflow`, `AddressSanitizer`. UNSUPPORTED gates: `target={{.*windows-msvc.*}},target=s390{{.*}},target=arm{{.*}} && !fast-unwinder-works`.

## Source Evidence
- RUN directives: 5; first directive: `%clangxx_asan -O0 %s -o %t && not %run %t 2>&1 | FileCheck %s`
- Representative checks: `AddressSanitizer: heap-buffer-overflow`, `#0 {{.*}}main {{.*}}strndup_oob_test.cpp:[[@LINE-2]]`, `allocated by thread T{{.*}} here:`, `#{{[01]}} {{.*}}strndup`, `#{{.*}}main {{.*}}strndup_oob_test.cpp:[[@LINE-6]]`
