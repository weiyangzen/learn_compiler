# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/strchr.c

## Purpose
Test strchr for strict_string_checks=false does not look beyond necessary char.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `mmap`, `mprotect`, `memset`, `strchr`.

## Control Flow
Execution enters `main`. A libc/interceptor call is made on an intentionally sensitive buffer or format path. FileCheck expects `SEGV`, `AddressSanitizer`.

## Dependencies
C/C++ dependencies include `<assert.h>`, `<stdint.h>`, `<stdlib.h>`, `<string.h>`, `<sys/mman.h>`, `<unistd.h>`. lit dependencies include `%clang_asan`, `%run`, `FileCheck`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with virtual memory and shadow mapping, POSIX ASan runtime behavior.

## Risks
Allocator and virtual-memory assumptions depend on OS limits and ASan shadow mapping; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
3 RUN directive(s) compile or execute the test. FileCheck patterns assert `SEGV`, `AddressSanitizer`.

## Source Evidence
- RUN directives: 3; first directive: `%clang_asan %s -o %t`
- Representative checks: `AddressSanitizer: {{SEGV|BUS}} on unknown address`
