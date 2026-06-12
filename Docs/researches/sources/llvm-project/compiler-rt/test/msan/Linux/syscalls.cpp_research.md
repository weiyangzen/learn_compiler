# Research: sources/llvm-project/compiler-rt/test/msan/Linux/syscalls.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/msan/Linux/syscalls.cpp` is a Linux-focused regression test that exercises a Linux-specific MemorySanitizer interceptor or syscall boundary. The file focuses on `syscalls.cpp` / syscalls, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `main`.

Data structures/classes declared locally: `iocb`, `iovec`.

Notable globals or test data: `kTen`, `kFortyTwo`, `prio`, `iocb`, `vec`, `max_events`, `sigset`, `timespec`.

Sanitizer/runtime APIs exercised: `__msan_unpoison`, `__sanitizer_syscall_pre_recvmsg`, `__sanitizer_syscall_pre_rt_sigpending`, `__sanitizer_syscall_pre_getdents`, `__sanitizer_syscall_pre_getdents64`, `__sanitizer_syscall_post_recvmsg`, `__sanitizer_syscall_post_rt_sigpending`, `__sanitizer_syscall_post_getdents`, `__sanitizer_syscall_post_getdents64`, `__msan_test_shadow`, `__msan_poison`, `__sanitizer_syscall_post_clock_getres`, `__sanitizer_syscall_post_clock_gettime`, `__sanitizer_syscall_post_read`, `__sanitizer_syscall_post_newfstatat`, `__sanitizer_syscall_post_mq_timedreceive`, `__sanitizer_syscall_post_ptrace`, `__sanitizer_syscall_pre_io_submit`, `and 11 more`.

External C/C++/POSIX APIs under test: `memset`.

Headers show dependencies on `assert.h`, `errno.h`, `glob.h`, `stdio.h`, `string.h`, `linux/aio_abi.h`, `signal.h`, `sys/epoll.h`, `sys/ptrace.h`, `sys/stat.h`, `sys/uio.h`, `sanitizer/linux_syscall_hooks.h`, `sanitizer/msan_interface.h`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. The lit flow has 2 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `assert.h`, `errno.h`, `glob.h`, `stdio.h`, `string.h`, `linux/aio_abi.h`, `signal.h`, `sys/epoll.h`, `sys/ptrace.h`, `sys/stat.h`, `sys/uio.h`, `sanitizer/linux_syscall_hooks.h`, `sanitizer/msan_interface.h`.

literal test flags/substitutions: `%clang`, `%clangxx`, `%run`.

The path and APIs make this test Linux-specific; it depends on Linux libc/kernel behavior for the targeted syscall or library interface.

## Integration Points

Integrated through lit `RUN` commands that compile with MemorySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

The test depends on exact shadow poisoning and diagnostic offsets, so optimizer, interceptor, or ABI changes can shift expected reports. OS interactions can be sensitive to kernel/libc behavior, resource limits, ASLR, signal timing, or descriptor cleanup.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_msan -O0 %s -o %t && %run %t 2>&1; RUN: %clangxx_msan -O3 %s -o %t && %run %t 2>&1.

Relevant compiler/runtime knobs visible in the file include `%clang`, `%clangxx`, `%run`.
