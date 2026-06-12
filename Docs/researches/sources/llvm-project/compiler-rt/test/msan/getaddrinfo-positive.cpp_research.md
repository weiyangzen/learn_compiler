# Research: sources/llvm-project/compiler-rt/test/msan/getaddrinfo-positive.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/msan/getaddrinfo-positive.cpp` is a regression test that exercises MemorySanitizer instrumentation, origins, interceptors, or runtime interfaces. The file focuses on `getaddrinfo-positive.cpp` / getaddrinfo positive, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `main`.

Data structures/classes declared locally: `addrinfo`.

Notable globals or test data: `z`, `hint`, `res`.

External C/C++/POSIX APIs under test: `getaddrinfo`.

Headers show dependencies on `sys/types.h`, `sys/socket.h`, `netdb.h`, `stdlib.h`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. Branching/variant structure is visible through if ( x1, often matching separate `RUN` macro variants. The lit flow has 4 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `sys/types.h`, `sys/socket.h`, `netdb.h`, `stdlib.h`.

literal test flags/substitutions: `%clang`, `%clangxx`, `%run`, `FileCheck`, `not %run`.

## Integration Points

Integrated through lit `RUN` commands that compile with MemorySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

The test depends on exact shadow poisoning and diagnostic offsets, so optimizer, interceptor, or ABI changes can shift expected reports. OS interactions can be sensitive to kernel/libc behavior, resource limits, ASLR, signal timing, or descriptor cleanup. Expected-failure `not %run` lines require the program to fail for the intended sanitizer reason rather than an unrelated crash or assertion.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_msan -O0 %s -o %t && not %run %t >%t.out 2>&1; RUN: FileCheck %s < %t.out; RUN: %clangxx_msan -O3 %s -o %t && not %run %t >%t.out 2>&1; ... (4 total).

FileCheck/diagnostic anchors include 3 annotated expectation line(s), covering prefixes or messages such as: CHECK: Uninitialized bytes in getaddrinfo at offset 0 inside [0x{{.*}}, 48); CHECK: WARNING: MemorySanitizer: use-of-uninitialized-value; CHECK: #0 {{.*}} in main {{.*}}getaddrinfo-positive.cpp:[[@LINE-3]].

Relevant compiler/runtime knobs visible in the file include `%clang`, `%clangxx`, `%run`, `FileCheck`, `not %run`.
