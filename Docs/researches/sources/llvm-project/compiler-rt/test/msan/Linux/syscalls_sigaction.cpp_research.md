# Research: sources/llvm-project/compiler-rt/test/msan/Linux/syscalls_sigaction.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/msan/Linux/syscalls_sigaction.cpp` is a Linux-focused regression test that exercises a Linux-specific MemorySanitizer interceptor or syscall boundary. The file focuses on `syscalls_sigaction.cpp` / syscalls sigaction, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `main`.

Data structures/classes declared locally: `my_kernel_sigaction`.

Notable globals or test data: `handler`, `restorer`, `mask`, `act`.

Sanitizer/runtime APIs exercised: `__msan_poison`, `__sanitizer_syscall_pre_rt_sigaction`, `__sanitizer_syscall_post_rt_sigaction`, `__msan_test_shadow`.

External C/C++/POSIX APIs under test: `memset`.

Headers show dependencies on `assert.h`, `signal.h`, `string.h`, `sanitizer/linux_syscall_hooks.h`, `sanitizer/msan_interface.h`.

Preprocessor feature switches/macros include `defined`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. Branching/variant structure is visible through #if x3, #elif x2, often matching separate `RUN` macro variants. The lit flow has 4 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `assert.h`, `signal.h`, `string.h`, `sanitizer/linux_syscall_hooks.h`, `sanitizer/msan_interface.h`.

literal test flags/substitutions: `%clang`, `%clangxx`, `%run`, `not %run`.

The path and APIs make this test Linux-specific; it depends on Linux libc/kernel behavior for the targeted syscall or library interface.

## Integration Points

Integrated through lit `RUN` commands that compile with MemorySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

The test depends on exact shadow poisoning and diagnostic offsets, so optimizer, interceptor, or ABI changes can shift expected reports. OS interactions can be sensitive to kernel/libc behavior, resource limits, ASLR, signal timing, or descriptor cleanup. Expected-failure `not %run` lines require the program to fail for the intended sanitizer reason rather than an unrelated crash or assertion.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_msan -DPRE1 -O0 %s -o %t && not %run %t 2>&1; RUN: %clangxx_msan -DPRE2 -O0 %s -o %t && not %run %t 2>&1; RUN: %clangxx_msan -DPRE3 -O0 %s -o %t && not %run %t 2>&1; ... (4 total).

Relevant compiler/runtime knobs visible in the file include `%clang`, `%clangxx`, `%run`, `not %run`.
