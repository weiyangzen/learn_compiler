# Research: sources/llvm-project/compiler-rt/test/msan/Linux/cmsghdr.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/msan/Linux/cmsghdr.cpp` is a Linux-focused regression test that exercises a Linux-specific MemorySanitizer interceptor or syscall boundary. The file focuses on `cmsghdr.cpp` / cmsghdr, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `main`.

Data structures/classes declared locally: `sockaddr_un`, `iovec`, `msghdr`, `cmsghdr`, `ucred`.

Notable globals or test data: `kBufSize`, `ret`, `buf`, `client_thread`, `serveraddr`, `sock`, `sockfd`, `iov`, `msg`, `kNumFds`, `controlbuf`, `myfds`, `and 1 more`.

Sanitizer/runtime APIs exercised: `__msan_poison`.

External C/C++/POSIX APIs under test: `socketpair`, `memcpy`, `sendmsg`.

Headers show dependencies on `assert.h`, `stdio.h`, `unistd.h`, `stdlib.h`, `string.h`, `errno.h`, `netdb.h`, `sys/types.h`, `sys/socket.h`, `sys/un.h`, `sanitizer/msan_interface.h`.

Preprocessor feature switches/macros include `POISONFD`, `POISONLEVEL`, `POISONTYPE`, `POISONLEN`, `POISONCRED`, `POISONLEVEL2`, `POISONTYPE2`, `POISONLEN2`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. Branching/variant structure is visible through #if x8, #ifdef x8, if ( x1, for ( x1, often matching separate `RUN` macro variants. The lit flow has 9 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `assert.h`, `stdio.h`, `unistd.h`, `stdlib.h`, `string.h`, `errno.h`, `netdb.h`, `sys/types.h`, `sys/socket.h`, `sys/un.h`, `sanitizer/msan_interface.h`.

literal test flags/substitutions: `%clang`, `%clangxx`, `%run`, `FileCheck`, `not %run`.

Platform annotations: UNSUPPORTED: android.

The path and APIs make this test Linux-specific; it depends on Linux libc/kernel behavior for the targeted syscall or library interface.

## Integration Points

Integrated through lit `RUN` commands that compile with MemorySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

Platform annotations are part of correctness; broadening support can make the test fail on unsupported libc, kernel, or architecture combinations. The test depends on exact shadow poisoning and diagnostic offsets, so optimizer, interceptor, or ABI changes can shift expected reports. OS interactions can be sensitive to kernel/libc behavior, resource limits, ASLR, signal timing, or descriptor cleanup. Expected-failure `not %run` lines require the program to fail for the intended sanitizer reason rather than an unrelated crash or assertion.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_msan %s -std=c++11 -DSENDMSG -DPOISONFD -o %t && not %run %t 2>&1 | FileCheck %s --check-prefix=SENDMSG; RUN: %clangxx_msan %s -std=c++11 -DSENDMSG -DPOISONCRED -o %t && not %run %t 2>&1 | FileCheck %s --check-prefix=SENDMSG; RUN: %clangxx_msan %s -std=c++11 -DSENDMSG -DPOISONLEN -o %t && not %run %t 2>&1 | FileCheck %s --check-prefix=SENDMSG; ... (9 total).

FileCheck/diagnostic anchors include 2 annotated expectation line(s), covering prefixes or messages such as: SENDMSG: MemorySanitizer: use-of-uninitialized-value; NEGATIVE: == done.

The source declares gating annotations: UNSUPPORTED: android.

Relevant compiler/runtime knobs visible in the file include `%clang`, `%clangxx`, `%run`, `FileCheck`, `not %run`.
