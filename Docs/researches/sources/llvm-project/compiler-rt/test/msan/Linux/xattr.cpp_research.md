# Research: sources/llvm-project/compiler-rt/test/msan/Linux/xattr.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/msan/Linux/xattr.cpp` is a Linux-focused regression test that exercises a Linux-specific MemorySanitizer interceptor or syscall boundary. The file focuses on `xattr.cpp` / xattr, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `listxattr_wrapper`, `llistxattr_wrapper`, `flistxattr_wrapper`, `getxattr_wrapper`, `lgetxattr_wrapper`, `fgetxattr_wrapper`, `test_list`, `test_get_single_attr`, `test_get`, `main`.

Notable globals or test data: `g_path`, `g_fd`, `buf_size`, `res`, `true`, `false`, `attr_list_len`, `argv_size`, `attr_list_size`.

Sanitizer/runtime APIs exercised: `__msan_test_shadow`, `__msan_unpoison`.

External C/C++/POSIX APIs under test: `malloc`, `free`, `open`.

Headers show dependencies on `argz.h`, `assert.h`, `sys/types.h`, `errno.h`, `fcntl.h`, `stdio.h`, `stdlib.h`, `string.h`, `sanitizer/msan_interface.h`.

Preprocessor feature switches/macros include `ENOATTR`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. Branching/variant structure is visible through #if x1, #ifndef x1, if ( x6, for ( x1, while ( x2, often matching separate `RUN` macro variants. The lit flow has 3 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `argz.h`, `assert.h`, `sys/types.h`, `errno.h`, `fcntl.h`, `stdio.h`, `stdlib.h`, `string.h`, `sanitizer/msan_interface.h`.

literal test flags/substitutions: `%clang`, `%clangxx`, `%run`.

The path and APIs make this test Linux-specific; it depends on Linux libc/kernel behavior for the targeted syscall or library interface.

## Integration Points

Integrated through lit `RUN` commands that compile with MemorySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

The test depends on exact shadow poisoning and diagnostic offsets, so optimizer, interceptor, or ABI changes can shift expected reports.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_msan -O0 %s -o %t && %run %t %p 2>&1; RUN: %clangxx_msan -O0 -D_FILE_OFFSET_BITS=64 %s -o %t && %run %t %p 2>&1; RUN: %clangxx_msan -O3 %s -o %t && %run %t %p 2>&1.

Relevant compiler/runtime knobs visible in the file include `%clang`, `%clangxx`, `%run`.
