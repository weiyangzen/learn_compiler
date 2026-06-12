# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/asan-sigbus.cpp

## Purpose
Check handle_bus flag Defaults to true

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `mmap`, `write`. Compile-time roles or feature flags: `MAP_FILE`.

## Control Flow
Conditional compilation switches roles through `MAP_FILE`. Execution enters `main`. FileCheck expects `AddressSanitizer`, `ERROR`.

## Dependencies
C/C++ dependencies include `<assert.h>`, `<fcntl.h>`, `<stdio.h>`, `<stdlib.h>`, `<sys/mman.h>`, `<unistd.h>`, `<string>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`. unsupported configurations are `ios`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with shared library and dynamic loader integration, signal/exception handling, virtual memory and shadow mapping, POSIX ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Allocator and virtual-memory assumptions depend on OS limits and ASan shadow mapping; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
3 RUN directive(s) compile or execute the test. FileCheck patterns assert `AddressSanitizer`, `ERROR`. UNSUPPORTED gates: `ios`.

## Source Evidence
- RUN directives: 3; first directive: `%clangxx_asan -std=c++11 %s -o %t`
- Representative checks: `DEADLYSIGNAL`, `DEADLYSIGNAL`, `ERROR: AddressSanitizer: BUS`
