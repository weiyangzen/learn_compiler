# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/stack-overflow-recovery-mode.cpp

## Purpose
Test that ASan doesn't hang on stack overflow in recovery mode. Issue #109771

## Important APIs/Data Structures
Primary local definitions: `LimitStackAndReexec`, `main`. Important runtime/library calls and hooks: `setrlimit`, `getrlimit`.

## Control Flow
Execution enters `LimitStackAndReexec`, `main`. FileCheck expects `stack-overflow`.

## Dependencies
C/C++ dependencies include `<assert.h>`, `<unistd.h>`, `<sys/mman.h>`, `<sys/resource.h>`. lit dependencies include `%clang_asan`, `FileCheck`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with stack poisoning/unpoisoning and unwinding, Linux-specific ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Allocator and virtual-memory assumptions depend on OS limits and ASan shadow mapping; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
2 RUN directive(s) compile or execute the test. FileCheck patterns assert `stack-overflow`. XFAIL markers: `target={{sparc.*-.*-linux.*}}`.

## Source Evidence
- RUN directives: 2; first directive: `%clang_asan -O0 -fsanitize-recover=address %s -o %t`
- Representative checks: `{{stack-overflow on address 0x.* \(pc 0x.* bp 0x.* sp 0x.* T.*\)}}`
