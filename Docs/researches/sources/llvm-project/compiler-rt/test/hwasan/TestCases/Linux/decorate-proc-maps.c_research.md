# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/Linux/decorate-proc-maps.c

## Purpose

`sources/llvm-project/compiler-rt/test/hwasan/TestCases/Linux/decorate-proc-maps.c` checks HWASan decoration of /proc/self/maps entries.

## Important APIs/Data Structures

Primary APIs/functions visible in the file: `write`, `fprintf`, `pthread_t`, `malloc`, `pthread_create`, `pthread_join`, `free`. File-local functions or entry points: `CopyFdToFd`, `main`. Includes: `errno.h`, `fcntl.h`, `pthread.h`, `stdio.h`, `stdlib.h`, `sys/stat.h`, `sys/types.h`, `unistd.h`. Macros/data constants: no file-local macros. The most important observable checks are: got > 0; got == 0; errno != EAGAIN || errno != EWOULDBLOCK || errno != EINTR.

## Control Flow

The test enters through `CopyFdToFd`, sets up allocations, mappings, threads, fork/context state, or tagged pointers, then verifies HWASan behavior through assertions, RSS checks, or expected diagnostics. notable literals or tokens include `error reading file, errno %d\n`, `/proc/self/maps`.

## Dependencies

This HWASan test depends on `%clang_hwasan`, HWAddressSanitizer runtime support, target OS/kernel behavior, and includes (`errno.h`, `fcntl.h`, `pthread.h`, `stdio.h`, `stdlib.h`, `sys/stat.h`, `sys/types.h`, `unistd.h`).

## Integration Points

It integrates with HWASan tag instrumentation, allocator interceptors, platform-specific lit features, and FileCheck or assertion-based diagnostics.

## Risks

HWASan tests are sensitive to pointer-tagging support, kernel behavior, allocator alignment, thread/fork semantics, and shadow-memory layout; platform drift can create flakes or missed reports.

## Test/Build Signals

Lit/build directives: %clang_hwasan -mllvm -hwasan-globals=0  -g %s -o %t; %env_hwasan_opts=decorate_proc_maps=1 %run %t 2>&1 | FileCheck %s --check-prefix=A; %env_hwasan_opts=decorate_proc_maps=1 %run %t 2>&1 | FileCheck %s --check-prefix=B No explicit REQUIRES/UNSUPPORTED/XFAIL marker is present in this file. Passing signals come from the listed assertions, expected sanitizer reports, FileCheck patterns, configured lit substitutions, or successful suite configuration, depending on whether this file is a test source, helper, data input, or build configuration.
