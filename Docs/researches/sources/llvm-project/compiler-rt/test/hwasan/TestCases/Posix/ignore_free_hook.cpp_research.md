# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/Posix/ignore_free_hook.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/hwasan/TestCases/Posix/ignore_free_hook.cpp` checks HWASan free-hook ignoring behavior on POSIX.

## Important APIs/Data Structures

Primary APIs/functions visible in the file: `__sanitizer_free_hook`, `fprintf`, `__sanitizer_ignore_free_hook`, `malloc`, `free`, `__hwasan_enable_allocator_tagging`. File-local functions or entry points: `allocate`, `deallocate`, `basic_hook_works`, `ignore`, `ignore_twice`, `ignore_a_lot`, `double_delete`, `main`. Includes: `sanitizer/hwasan_interface.h`, `stdio.h`, `stdlib.h`. Macros/data constants: `WEAK_ON_APPLE`. The most important observable checks are: __APPLE__; ptr == glob_ptr; ptr != glob_ptr.

## Control Flow

The test enters through `allocate`, sets up allocations, mappings, threads, fork/context state, or tagged pointers, then verifies HWASan behavior through assertions, RSS checks, or expected diagnostics. notable literals or tokens include `C`, `Free Hook\n`, `Free Ignored\n`, `Free Respected\n`.

## Dependencies

This HWASan test depends on `%clang_hwasan`, HWAddressSanitizer runtime support, target OS/kernel behavior, and includes (`sanitizer/hwasan_interface.h`, `stdio.h`, `stdlib.h`).

## Integration Points

It integrates with HWASan tag instrumentation, allocator interceptors, platform-specific lit features, and FileCheck or assertion-based diagnostics.

## Risks

HWASan tests are sensitive to pointer-tagging support, kernel behavior, allocator alignment, thread/fork semantics, and shadow-memory layout; platform drift can create flakes or missed reports.

## Test/Build Signals

Lit/build directives: %clangxx_hwasan -O2 %s -o %t -DTEST=basic_hook_works && not %run %t \; 2>&1 | FileCheck %s -check-prefix=CHECK-BASIC; %clangxx_hwasan -O2 %s -o %t -DTEST=ignore && %run %t \; 2>&1 | FileCheck %s -check-prefix=CHECK-IGNORE No explicit REQUIRES/UNSUPPORTED/XFAIL marker is present in this file. Passing signals come from the listed assertions, expected sanitizer reports, FileCheck patterns, configured lit substitutions, or successful suite configuration, depending on whether this file is a test source, helper, data input, or build configuration.
