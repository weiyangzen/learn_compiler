# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/stack-overflow-sigbus.cpp

## Purpose
Test ASan detection of stack-overflow condition when Linux sends SIGBUS. Issue #109771

## Important APIs/Data Structures
Primary local definitions: `recursive_func`, `LimitStackAndReexec`, `main`. Important runtime/library calls and hooks: `mmap`, `setrlimit`, `getrlimit`, `fopen`, `fgets`.

## Control Flow
Execution enters `recursive_func`, `LimitStackAndReexec`, `main`. FileCheck expects `stack-overflow`, `SEGV`, `SIGBUS`.

## Dependencies
C/C++ dependencies include `<assert.h>`, `<stdio.h>`, `<stdlib.h>`, `<string.h>`, `<unistd.h>`, `<sys/mman.h>`, `<sys/resource.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with signal/exception handling, stack poisoning/unpoisoning and unwinding, virtual memory and shadow mapping, Linux-specific ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Allocator and virtual-memory assumptions depend on OS limits and ASan shadow mapping; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
1 RUN directive(s) compile or execute the test. FileCheck patterns assert `stack-overflow`. XFAIL markers: `target={{sparc.*-.*-linux.*}}`.

## Source Evidence
- RUN directives: 1; first directive: `%clangxx_asan -O0 %s -o %t && %env_asan_opts=use_sigaltstack=1 not %run %t 2>&1 | FileCheck %s`
- Representative checks: `{{stack-overflow on address 0x.* \(pc 0x.* bp 0x.* sp 0x.* T.*\)}}`
