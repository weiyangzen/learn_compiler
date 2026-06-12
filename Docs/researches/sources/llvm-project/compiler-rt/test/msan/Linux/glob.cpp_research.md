# Research: sources/llvm-project/compiler-rt/test/msan/Linux/glob.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/msan/Linux/glob.cpp` is a Linux-focused regression test that exercises a Linux-specific MemorySanitizer interceptor or syscall boundary. The file focuses on `glob.cpp` / glob, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `main`.

Notable globals or test data: `buf`, `globbuf`, `res`.

External C/C++/POSIX APIs under test: `glob`, `strlen`.

Headers show dependencies on `assert.h`, `glob.h`, `stdio.h`, `string.h`, `errno.h`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. The lit flow has 3 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `assert.h`, `glob.h`, `stdio.h`, `string.h`, `errno.h`.

literal test flags/substitutions: `%clang`, `%clangxx`, `%run`, `FileCheck`.

The path and APIs make this test Linux-specific; it depends on Linux libc/kernel behavior for the targeted syscall or library interface.

## Integration Points

Integrated through lit `RUN` commands that compile with MemorySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

OS interactions can be sensitive to kernel/libc behavior, resource limits, ASLR, signal timing, or descriptor cleanup.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_msan -O0 %s -o %t && %run %t %p 2>&1 | FileCheck %s; RUN: %clangxx_msan -O0 -D_FILE_OFFSET_BITS=64 %s -o %t && %run %t %p 2>&1 | FileCheck %s; RUN: %clangxx_msan -O3 %s -o %t && %run %t %p 2>&1 | FileCheck %s.

FileCheck/diagnostic anchors include 1 annotated expectation line(s), covering prefixes or messages such as: CHECK: PASS.

Relevant compiler/runtime knobs visible in the file include `%clang`, `%clangxx`, `%run`, `FileCheck`.
