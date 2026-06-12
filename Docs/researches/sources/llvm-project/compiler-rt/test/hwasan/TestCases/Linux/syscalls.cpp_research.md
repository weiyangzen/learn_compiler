# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/Linux/syscalls.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/hwasan/TestCases/Linux/syscalls.cpp` checks HWASan interaction with syscall argument checking and tagged pointers.

## Important APIs/Data Structures

Primary APIs/functions visible in the file: `malloc`, `__sanitizer_syscall_`, `__hwasan_enable_allocator_tagging`, `__sanitizer_syscall_pre_recvmsg`, `free`, `fprintf`. File-local functions or entry points: `main`. Includes: `assert.h`, `errno.h`, `glob.h`, `malloc.h`, `stdio.h`, `string.h`, `sanitizer/hwasan_interface.h`, `sanitizer/linux_syscall_hooks.h`. Macros/data constants: no file-local macros. The most important observable checks are: HWAddressSanitizer: tag-mismatch on address [[PTR:0x[a-f0-9]+]]; Cause: heap-buffer-overflow; [[PTR]] is located 1 bytes before a 1000-byte region.

## Control Flow

The test enters through `main`, sets up allocations, mappings, threads, fork/context state, or tagged pointers, then verifies HWASan behavior through assertions, RSS checks, or expected diagnostics. notable literals or tokens include `RETURN_FROM_TEST\n`.

## Dependencies

This HWASan test depends on `%clang_hwasan`, HWAddressSanitizer runtime support, target OS/kernel behavior, and includes (`assert.h`, `errno.h`, `glob.h`, `malloc.h`, `stdio.h`, `string.h`, `sanitizer/hwasan_interface.h`, `sanitizer/linux_syscall_hooks.h`).

## Integration Points

It integrates with HWASan tag instrumentation, allocator interceptors, platform-specific lit features, and FileCheck or assertion-based diagnostics.

## Risks

HWASan tests are sensitive to pointer-tagging support, kernel behavior, allocator alignment, thread/fork semantics, and shadow-memory layout; platform drift can create flakes or missed reports.

## Test/Build Signals

Lit/build directives: %clangxx_hwasan -O0 %s -o %t && not %env_hwasan_opts=symbolize=0 %run %t 2>&1 | FileCheck %s --implicit-check-not=RETURN_FROM_TEST; %clangxx_hwasan -O3 %s -o %t && not %env_hwasan_opts=symbolize=0 %run %t 2>&1 | FileCheck %s --implicit-check-not=RETURN_FROM_TEST; %clangxx_hwasan -O0 %s -o %t && not %env_hwasan_opts=halt_on_error=0:symbolize=0 %run %t 2>&1 | FileCheck %s --implicit-check-not=RETURN_FROM_TEST --check-prefixes=CHECK,RECOVER unsupported: android Passing signals come from the listed assertions, expected sanitizer reports, FileCheck patterns, configured lit substitutions, or successful suite configuration, depending on whether this file is a test source, helper, data input, or build configuration.
