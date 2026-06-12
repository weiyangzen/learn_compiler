# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/Posix/posix_memalign-alignment.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/hwasan/TestCases/Posix/posix_memalign-alignment.cpp` checks HWASan allocator alignment guarantees for posix_memalign.

## Important APIs/Data Structures

Primary APIs/functions visible in the file: `posix_memalign`, `printf`. File-local functions or entry points: `main`. Includes: `stdio.h`, `stdlib.h`. Macros/data constants: no file-local macros. The most important observable checks are: ERROR: HWAddressSanitizer: invalid alignment requested in posix_memalign: 17; {{#0 0x.* in .*posix_memalign}}; {{#1 0x.* in main .*posix_memalign-alignment.cpp:}}[[@LINE-3]]; SUMMARY: HWAddressSanitizer: invalid-posix-memalign-alignment {{.*}} in main.

## Control Flow

The test enters through `main`, sets up allocations, mappings, threads, fork/context state, or tagged pointers, then verifies HWASan behavior through assertions, RSS checks, or expected diagnostics. notable literals or tokens include `pointer after failed posix_memalign: %zd\n`.

## Dependencies

This HWASan test depends on `%clang_hwasan`, HWAddressSanitizer runtime support, target OS/kernel behavior, and includes (`stdio.h`, `stdlib.h`).

## Integration Points

It integrates with HWASan tag instrumentation, allocator interceptors, platform-specific lit features, and FileCheck or assertion-based diagnostics.

## Risks

HWASan tests are sensitive to pointer-tagging support, kernel behavior, allocator alignment, thread/fork semantics, and shadow-memory layout; platform drift can create flakes or missed reports.

## Test/Build Signals

Lit/build directives: %clangxx_hwasan -O0 %s -o %t; %env_hwasan_opts=allocator_may_return_null=0 not %run %t 2>&1 | FileCheck %s; %env_hwasan_opts=allocator_may_return_null=1 %run %t 2>&1 | FileCheck %s --check-prefix=CHECK-NULL No explicit REQUIRES/UNSUPPORTED/XFAIL marker is present in this file. Passing signals come from the listed assertions, expected sanitizer reports, FileCheck patterns, configured lit substitutions, or successful suite configuration, depending on whether this file is a test source, helper, data input, or build configuration.
