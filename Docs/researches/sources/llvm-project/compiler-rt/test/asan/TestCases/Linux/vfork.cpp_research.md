# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/vfork.cpp

## Purpose
This Linux AddressSanitizer test exercises `vfork.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `vfork`, `wait`, `__asan`, `__asan_poison_memory_region`, `__asan_address_is_poisoned`.

## Control Flow
Execution enters `main`. A child thread or process path exercises runtime state outside the initial thread.

## Dependencies
C/C++ dependencies include `<assert.h>`, `<sys/types.h>`, `<sys/wait.h>`, `<unistd.h>`, `<stdio.h>`, `<sanitizer/asan_interface.h>`. lit dependencies include `%clang_asan`, `%run`. requires `aarch64-target-arch || x86_64-target-arch || i386-target-arch || arm-target-arch || riscv64-target-arch || loongarch64-target-arch`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with Linux-specific ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Kernel, signal, process, or sandbox behavior can make failures environment-sensitive.

## Test/Build Signals
1 RUN directive(s) compile or execute the test. REQUIRES gates: `aarch64-target-arch || x86_64-target-arch || i386-target-arch || arm-target-arch || riscv64-target-arch || loongarch64-target-arch`.

## Source Evidence
- RUN directives: 1; first directive: `%clang_asan -O0 %s -o %t && %run %t 2>&1`
