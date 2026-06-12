# Research: sources/llvm-project/compiler-rt/test/msan/Linux/glob_altdirfunc.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/msan/Linux/glob_altdirfunc.cpp` is a Linux-focused regression test that exercises a Linux-specific MemorySanitizer interceptor or syscall boundary. The file focuses on `glob_altdirfunc.cpp` / glob altdirfunc, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `my_gl_closedir`, `my_gl_lstat`, `my_gl_stat`, `main`.

Data structures/classes declared locally: `dirent`.

Notable globals or test data: `d`, `buf`, `globbuf`, `res`.

Sanitizer/runtime APIs exercised: `__msan_poison`, `__msan_test_shadow`.

External C/C++/POSIX APIs under test: `strlen`, `glob`, `globfree`.

Headers show dependencies on `assert.h`, `glob.h`, `stdio.h`, `stdlib.h`, `string.h`, `errno.h`, `sys/stat.h`, `sys/types.h`, `dirent.h`, `unistd.h`, `sanitizer/msan_interface.h`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. Branching/variant structure is visible through if ( x5, for ( x1, often matching separate `RUN` macro variants. The lit flow has 3 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `assert.h`, `glob.h`, `stdio.h`, `stdlib.h`, `string.h`, `errno.h`, `sys/stat.h`, `sys/types.h`, `dirent.h`, `unistd.h`, `sanitizer/msan_interface.h`.

literal test flags/substitutions: `%clang`, `%clangxx`, `%run`, `FileCheck`.

The path and APIs make this test Linux-specific; it depends on Linux libc/kernel behavior for the targeted syscall or library interface.

## Integration Points

Integrated through lit `RUN` commands that compile with MemorySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

The test depends on exact shadow poisoning and diagnostic offsets, so optimizer, interceptor, or ABI changes can shift expected reports. OS interactions can be sensitive to kernel/libc behavior, resource limits, ASLR, signal timing, or descriptor cleanup.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_msan -O0 %s -o %t && %run %t %p 2>&1 | FileCheck %s; RUN: %clangxx_msan -O0 -D_FILE_OFFSET_BITS=64 %s -o %t && %run %t %p 2>&1 | FileCheck %s; RUN: %clangxx_msan -O3 %s -o %t && %run %t %p 2>&1 | FileCheck %s.

FileCheck/diagnostic anchors include 1 annotated expectation line(s), covering prefixes or messages such as: CHECK: PASS.

Relevant compiler/runtime knobs visible in the file include `%clang`, `%clangxx`, `%run`, `FileCheck`.
