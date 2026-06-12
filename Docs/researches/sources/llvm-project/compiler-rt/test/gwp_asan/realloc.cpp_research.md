# Research: sources/llvm-project/compiler-rt/test/gwp_asan/realloc.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/gwp_asan/realloc.cpp` tests GWP-ASan behavior around realloc growth, shrink, and freed old pointers.

## Important APIs/Data Structures

Primary APIs/functions visible in the file: `realloc`, `free`, `malloc`. File-local functions or entry points: `main`. Includes: `stdlib.h`. Macros/data constants: no file-local macros. The most important observable checks are: realloc(Ptr, 0) != NULL.

## Control Flow

The test allocates memory, performs the lifetime or bounds violation under `main`, and expects GWP-ASan to trap and report the allocation/deallocation context. the interesting path is controlled by allocation lifetime and address arithmetic.

## Dependencies

This GWP-ASan test depends on `%clang_gwp_asan`/`%clangxx_gwp_asan`, Scudo with GWP-ASan enabled, POSIX/libc allocation APIs, and includes (`stdlib.h`).

## Integration Points

It integrates with the guarded-pool allocator runtime and lit crash checking via `%expect_crash` and FileCheck diagnostics.

## Risks

The test relies on deterministic sampling (`GWP_ASAN_SampleRate=1` in suite config), guarded-page placement, and symbolization; allocator or platform changes can make the expected crash or stack text disappear.

## Test/Build Signals

Lit/build directives: %clangxx_gwp_asan %s -o %t -DTEST_MALLOC; %expect_crash %run %t 2>&1 | FileCheck %s --check-prefix CHECK-MALLOC; %clangxx_gwp_asan -std=c++98 %s -o %t -DTEST_FREE; %expect_crash %run %t 2>&1 | FileCheck %s --check-prefix CHECK-FREE requires: gwp_asan Passing signals come from the listed assertions, expected sanitizer reports, FileCheck patterns, configured lit substitutions, or successful suite configuration, depending on whether this file is a test source, helper, data input, or build configuration.
