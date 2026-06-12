# Research: sources/llvm-project/compiler-rt/test/msan/Linux/process_vm_readv.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/msan/Linux/process_vm_readv.cpp` is a Linux-focused regression test that exercises a Linux-specific MemorySanitizer interceptor or syscall boundary. The file focuses on `process_vm_readv.cpp` / process vm readv, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `exit_dummy`, `main`.

Notable globals or test data: `libc_process_vm_readv`, `process_vm_readv`, `process_vm_writev`, `a`, `b`, `iov_a`, `iov_b`, `res`.

Sanitizer/runtime APIs exercised: `__msan_poison`, `__msan_check_mem_is_initialized`, `__msan_test_shadow`, `__msan_unpoison`.

External C/C++/POSIX APIs under test: `dlsym`, `memset`, `process_vm_readv`.

Headers show dependencies on `assert.h`, `dlfcn.h`, `sanitizer/msan_interface.h`, `stdio.h`, `string.h`, `sys/types.h`, `sys/uio.h`, `unistd.h`, `errno.h`.

Preprocessor feature switches/macros include `POSITIVE`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. Branching/variant structure is visible through #if x2, #ifdef x2, if ( x2, often matching separate `RUN` macro variants. The lit flow has 2 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `assert.h`, `dlfcn.h`, `sanitizer/msan_interface.h`, `stdio.h`, `string.h`, `sys/types.h`, `sys/uio.h`, `unistd.h`, `errno.h`.

literal test flags/substitutions: `%clang`, `%clangxx`, `%run`, `FileCheck`, `not %run`.

The path and APIs make this test Linux-specific; it depends on Linux libc/kernel behavior for the targeted syscall or library interface.

## Integration Points

Integrated through lit `RUN` commands that compile with MemorySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

The test depends on exact shadow poisoning and diagnostic offsets, so optimizer, interceptor, or ABI changes can shift expected reports. OS interactions can be sensitive to kernel/libc behavior, resource limits, ASLR, signal timing, or descriptor cleanup. Expected-failure `not %run` lines require the program to fail for the intended sanitizer reason rather than an unrelated crash or assertion.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_msan -std=c++11 -O0 %s -o %t && %run %t; RUN: %clangxx_msan -std=c++11 -O0 %s -o %t -DPOSITIVE && not %run %t 2>&1 | FileCheck %s.

FileCheck/diagnostic anchors include 2 annotated expectation line(s), covering prefixes or messages such as: "WARNING: MemorySanitizer: use-of-uninitialized-value (not really)\n");; CHECK: WARNING: MemorySanitizer: use-of-uninitialized-value.

Relevant compiler/runtime knobs visible in the file include `%clang`, `%clangxx`, `%run`, `FileCheck`, `not %run`.
