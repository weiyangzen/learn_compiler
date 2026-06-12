# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/asan_symbolize_script/anon_wrong_frame_number.cpp

## Purpose
This test case checks for a bug where anonymous code results in out-of-order stack frame numbers.

## Important APIs/Data Structures
Primary local definitions: `call_via_anon_page`, `crash`, `main`. Important runtime/library calls and hooks: `mmap`, `munmap`, `mprotect`, `write`, `memcpy`. Compile-time roles or feature flags: `__x86_64__`.

## Control Flow
Conditional compilation switches roles through `__x86_64__`. Execution enters `call_via_anon_page`, `crash`, `main`. A libc/interceptor call is made on an intentionally sensitive buffer or format path. FileCheck expects `stack-buffer-overflow`, `AddressSanitizer`.

## Dependencies
C/C++ dependencies include `<cstddef>`, `<cstdint>`, `<cstdio>`, `<cstring>`, `<sys/mman.h>`, `<unistd.h>`. lit dependencies include `%clangxx_asan`, `%run`, `FileCheck`. requires `x86-64-registered-target`. unsupported configurations are `android`, `aarch64`, `darwin`, `ios`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with ASan symbolization and log processing, stack poisoning/unpoisoning and unwinding, virtual memory and shadow mapping, POSIX ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Allocator and virtual-memory assumptions depend on OS limits and ASan shadow mapping; Diagnostic text and stack/coverage output are sensitive to unwind mode, symbolization, and optimization level; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
4 RUN directive(s) compile or execute the test. FileCheck patterns assert `stack-buffer-overflow`, `AddressSanitizer`. REQUIRES gates: `x86-64-registered-target`. UNSUPPORTED gates: `android`, `aarch64`, `darwin`, `ios`.

## Source Evidence
- RUN directives: 4; first directive: `%clangxx_asan -O0 -g %s -o %t`
- Representative checks: `AddressSanitizer: stack-buffer-overflow`, `WRITE of size`, `#0 0x{{[0-9a-fA-F]+}} in crash`, `#1 0x{{[0-9a-fA-F]+}}`, `#2 0x{{[0-9a-fA-F]+}} in main`
