# Research: sources/llvm-project/compiler-rt/test/msan/Linux/sunrpc_bytes.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/msan/Linux/sunrpc_bytes.cpp` is a Linux-focused regression test that exercises a Linux-specific MemorySanitizer interceptor or syscall boundary. The file focuses on `sunrpc_bytes.cpp` / sunrpc bytes, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `main`.

Notable globals or test data: `xdrs`, `buf`, `s`, `sz`, `res`, `s2`, `sz2`.

External C/C++/POSIX APIs under test: `strcpy`, `strcmp`.

Headers show dependencies on `assert.h`, `string.h`, `rpc/xdr.h`, `sanitizer/msan_interface.h`.

Preprocessor feature switches/macros include `UNINIT`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. Branching/variant structure is visible through #if x1, #ifndef x1, often matching separate `RUN` macro variants. The lit flow has 4 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `assert.h`, `string.h`, `rpc/xdr.h`, `sanitizer/msan_interface.h`.

literal test flags/substitutions: `%clang`, `%clangxx`, `%run`, `FileCheck`, `not %run`.

Platform annotations: REQUIRES: sunrpc.

The path and APIs make this test Linux-specific; it depends on Linux libc/kernel behavior for the targeted syscall or library interface.

## Integration Points

Integrated through lit `RUN` commands that compile with MemorySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

Platform annotations are part of correctness; broadening support can make the test fail on unsupported libc, kernel, or architecture combinations. The test depends on exact shadow poisoning and diagnostic offsets, so optimizer, interceptor, or ABI changes can shift expected reports. Expected-failure `not %run` lines require the program to fail for the intended sanitizer reason rather than an unrelated crash or assertion.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_msan -g -O0 %s -o %t && \; RUN:     %run %t 2>&1; RUN: %clangxx_msan -g -O0 -DUNINIT=1 %s -o %t && \; ... (4 total).

FileCheck/diagnostic anchors include 2 annotated expectation line(s), covering prefixes or messages such as: CHECK: MemorySanitizer: use-of-uninitialized-value; CHECK: {{in main.*sunrpc_bytes.cpp:}}[[@LINE-2]].

The source declares gating annotations: REQUIRES: sunrpc.

Relevant compiler/runtime knobs visible in the file include `%clang`, `%clangxx`, `%run`, `FileCheck`, `not %run`.
