# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/segv_read_write.c

## Purpose
This Linux AddressSanitizer test exercises `segv_read_write.c` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `Read`, `Write`, `main`. Important runtime/library calls and hooks: `mmap`, `munmap`, `signal`, `write`.

## Control Flow
Execution enters `Read`, `Write`, `main`. Signal or non-local-control-flow handling is part of the exercised path. FileCheck expects `SEGV`, `AddressSanitizer`.

## Dependencies
C/C++ dependencies include `<sys/mman.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`. unsupported configurations are `target={{(powerpc64|mips|s390).*}}`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with signal/exception handling, virtual memory and shadow mapping, Linux-specific ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Kernel, signal, process, or sandbox behavior can make failures environment-sensitive; Allocator and virtual-memory assumptions depend on OS limits and ASan shadow mapping; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
3 RUN directive(s) compile or execute the test. UNSUPPORTED gates: `target={{(powerpc64|mips|s390).*}}`.

## Source Evidence
- RUN directives: 3; first directive: `%clangxx_asan -std=c++11 -O0 %s -o %t`
