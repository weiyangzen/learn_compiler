# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/Linux/fixed-shadow.c

## Purpose

`sources/llvm-project/compiler-rt/test/hwasan/TestCases/Linux/fixed-shadow.c` validates fixed-shadow mapping setup for HWASan.

## Important APIs/Data Structures

Primary APIs/functions visible in the file: `__hwasan_enable_allocator_tagging`, `mmap`, `munmap`, `printf`. File-local functions or entry points: `main`. Includes: `assert.h`, `sanitizer/allocator_interface.h`, `sanitizer/hwasan_interface.h`, `stdio.h`, `stdlib.h`, `sys/mman.h`. Macros/data constants: no file-local macros. The most important observable checks are: failures < 48; (unsigned long long)p != addr; mmaps[i] == MAP_FAILED.

## Control Flow

The test enters through `main`, sets up allocations, mappings, threads, fork/context state, or tagged pointers, then verifies HWASan behavior through assertions, RSS checks, or expected diagnostics. notable literals or tokens include `Failed: %d\n`.

## Dependencies

This HWASan test depends on `%clang_hwasan`, HWAddressSanitizer runtime support, target OS/kernel behavior, and includes (`assert.h`, `sanitizer/allocator_interface.h`, `sanitizer/hwasan_interface.h`, `stdio.h`, `stdlib.h`, `sys/mman.h`).

## Integration Points

It integrates with HWASan tag instrumentation, allocator interceptors, platform-specific lit features, and FileCheck or assertion-based diagnostics.

## Risks

HWASan tests are sensitive to pointer-tagging support, kernel behavior, allocator alignment, thread/fork semantics, and shadow-memory layout; platform drift can create flakes or missed reports.

## Test/Build Signals

Lit/build directives: %clang_hwasan %s -o %t; %run %t; env HWASAN_OPTIONS=fixed_shadow_base=17592186044416 %run %t; env HWASAN_OPTIONS=fixed_shadow_base=4398046511104 %run %t requires: aarch64-target-arch; Clang unsupported: android Passing signals come from the listed assertions, expected sanitizer reports, FileCheck patterns, configured lit substitutions, or successful suite configuration, depending on whether this file is a test source, helper, data input, or build configuration.
