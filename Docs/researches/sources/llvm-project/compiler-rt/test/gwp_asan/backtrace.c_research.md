# Research: sources/llvm-project/compiler-rt/test/gwp_asan/backtrace.c

## Purpose

`sources/llvm-project/compiler-rt/test/gwp_asan/backtrace.c` verifies that GWP-ASan reports allocation, deallocation, and faulting stack frames for a use-after-free.

## Important APIs/Data Structures

Primary APIs/functions visible in the file: `malloc`, `free`. File-local functions or entry points: `free_mem`, `touch_mem`, `main`. Includes: `stdlib.h`. Macros/data constants: no file-local macros. The most important observable checks are: Use After Free; touch_mem; was deallocated; free_mem; was allocated; allocate_mem.

## Control Flow

The test allocates memory, performs the lifetime or bounds violation under `main`, and expects GWP-ASan to trap and report the allocation/deallocation context. the interesting path is controlled by allocation lifetime and address arithmetic.

## Dependencies

This GWP-ASan test depends on `%clang_gwp_asan`/`%clangxx_gwp_asan`, Scudo with GWP-ASan enabled, POSIX/libc allocation APIs, and includes (`stdlib.h`).

## Integration Points

It integrates with the guarded-pool allocator runtime and lit crash checking via `%expect_crash` and FileCheck diagnostics.

## Risks

The test relies on deterministic sampling (`GWP_ASAN_SampleRate=1` in suite config), guarded-page placement, and symbolization; allocator or platform changes can make the expected crash or stack text disappear.

## Test/Build Signals

Lit/build directives: %clang_gwp_asan -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer %s -g -o %t; %expect_crash %t 2>&1 | FileCheck %s; %clang_gwp_asan -fomit-frame-pointer -momit-leaf-frame-pointer %s -g -o %t; %expect_crash %t requires: gwp_asan unsupported: armhf-linux Passing signals come from the listed assertions, expected sanitizer reports, FileCheck patterns, configured lit substitutions, or successful suite configuration, depending on whether this file is a test source, helper, data input, or build configuration.
