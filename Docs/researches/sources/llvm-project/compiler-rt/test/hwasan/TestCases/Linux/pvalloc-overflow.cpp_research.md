# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/Linux/pvalloc-overflow.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/hwasan/TestCases/Linux/pvalloc-overflow.cpp` checks HWASan detection near pvalloc page-aligned allocation boundaries.

## Important APIs/Data Structures

Primary APIs/functions visible in the file: `pvalloc`, `malloc`, `strcmp`, `fprintf`. File-local functions or entry points: `main`. Includes: `assert.h`, `errno.h`, `malloc.h`, `stdint.h`, `string.h`, `unistd.h`. Macros/data constants: no file-local macros. The most important observable checks are: {{ERROR: HWAddressSanitizer: pvalloc parameters overflow: size .* rounded up to system page size .* cannot be represented in type size_t}}; {{#0 0x.* in .*pvalloc}}; {{#1 0x.* in main .*pvalloc-overflow.cpp:}}; SUMMARY: HWAddressSanitizer: pvalloc-overflow {{.*}} in main.

## Control Flow

The test enters through `main`, sets up allocations, mappings, threads, fork/context state, or tagged pointers, then verifies HWASan behavior through assertions, RSS checks, or expected diagnostics. notable literals or tokens include `m1`, `psm1`, `errno: %d\n`.

## Dependencies

This HWASan test depends on `%clang_hwasan`, HWAddressSanitizer runtime support, target OS/kernel behavior, and includes (`assert.h`, `errno.h`, `malloc.h`, `stdint.h`, `string.h`, `unistd.h`).

## Integration Points

It integrates with HWASan tag instrumentation, allocator interceptors, platform-specific lit features, and FileCheck or assertion-based diagnostics.

## Risks

HWASan tests are sensitive to pointer-tagging support, kernel behavior, allocator alignment, thread/fork semantics, and shadow-memory layout; platform drift can create flakes or missed reports.

## Test/Build Signals

Lit/build directives: %clangxx_hwasan -O0 %s -o %t; %env_hwasan_opts=allocator_may_return_null=0 not %run %t m1 2>&1 | FileCheck %s; %env_hwasan_opts=allocator_may_return_null=1     %run %t m1 2>&1 | FileCheck %s --check-prefix=CHECK-NULL; %env_hwasan_opts=allocator_may_return_null=0 not %run %t psm1 2>&1 | FileCheck %s unsupported: android Passing signals come from the listed assertions, expected sanitizer reports, FileCheck patterns, configured lit substitutions, or successful suite configuration, depending on whether this file is a test source, helper, data input, or build configuration.
