# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/Linux/swapcontext_annotation.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/hwasan/TestCases/Linux/swapcontext_annotation.cpp` tests HWASan annotations around swapcontext stack switching.

## Important APIs/Data Structures

Primary APIs/functions visible in the file: `__sanitizer_start_switch_fiber`, `__sanitizer_finish_switch_fiber`, `swapcontext`, `printf`, `getcontext`, `makecontext`, `malloc`, `free`, `__hwasan_handle_longjmp`, `__hwasan_handle_vfork`, `sigaction`. File-local functions or entry points: `LongJump`, `CallNoReturn`, `NextChild`, `Child`, `Run`, `handler`, `main`. Includes: `pthread.h`, `setjmp.h`, `signal.h`, `stdio.h`, `sys/time.h`, `ucontext.h`, `unistd.h`, `sanitizer/common_interface_defs.h`. Macros/data constants: no file-local macros. The most important observable checks are: Test passed.

## Control Flow

The test enters through `LongJump`, sets up allocations, mappings, threads, fork/context state, or tagged pointers, then verifies HWASan behavior through assertions, RSS checks, or expected diagnostics. notable literals or tokens include `hwaddress`, `NextChild from: %p %zu\n`, `NextChild: %p\n`, `swapcontext`, `Child: %p\n`.

## Dependencies

This HWASan test depends on `%clang_hwasan`, HWAddressSanitizer runtime support, target OS/kernel behavior, and includes (`pthread.h`, `setjmp.h`, `signal.h`, `stdio.h`, `sys/time.h`, `ucontext.h`, `unistd.h`, `sanitizer/common_interface_defs.h`).

## Integration Points

It integrates with HWASan tag instrumentation, allocator interceptors, platform-specific lit features, and FileCheck or assertion-based diagnostics.

## Risks

HWASan tests are sensitive to pointer-tagging support, kernel behavior, allocator alignment, thread/fork semantics, and shadow-memory layout; platform drift can create flakes or missed reports.

## Test/Build Signals

Lit/build directives: %clangxx_hwasan -std=c++11 -lpthread -O0 %s -o %t && %run %t 2>&1 | FileCheck %s; %clangxx_hwasan -std=c++11 -lpthread -O1 %s -o %t && %run %t 2>&1 | FileCheck %s; %clangxx_hwasan -std=c++11 -lpthread -O2 %s -o %t && %run %t 2>&1 | FileCheck %s; %clangxx_hwasan -std=c++11 -lpthread -O3 %s -o %t && %run %t 2>&1 | FileCheck %s requires: glibc-2.27 Passing signals come from the listed assertions, expected sanitizer reports, FileCheck patterns, configured lit substitutions, or successful suite configuration, depending on whether this file is a test source, helper, data input, or build configuration.
