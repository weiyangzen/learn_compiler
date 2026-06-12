# Research: sources/llvm-project/compiler-rt/test/gwp_asan/free_then_underflow.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/gwp_asan/free_then_underflow.cpp` writes before a freed allocation to test GWP-ASan use-after-free underflow reporting.

## Important APIs/Data Structures

Primary APIs/functions visible in the file: `free`, `malloc`. File-local functions or entry points: `main`. Includes: `cstdlib`, `page_size.h`. Macros/data constants: no file-local macros. The most important observable checks are: GWP-ASan detected a memory error; Use After Free.

## Control Flow

The test allocates memory, performs the lifetime or bounds violation under `main`, and expects GWP-ASan to trap and report the allocation/deallocation context. notable literals or tokens include `page_size.h`.

## Dependencies

This GWP-ASan test depends on `%clang_gwp_asan`/`%clangxx_gwp_asan`, Scudo with GWP-ASan enabled, POSIX/libc allocation APIs, and includes (`cstdlib`, `page_size.h`).

## Integration Points

It integrates with the guarded-pool allocator runtime and lit crash checking via `%expect_crash` and FileCheck diagnostics.

## Risks

The test relies on deterministic sampling (`GWP_ASAN_SampleRate=1` in suite config), guarded-page placement, and symbolization; allocator or platform changes can make the expected crash or stack text disappear.

## Test/Build Signals

Lit/build directives: %clangxx_gwp_asan %s -o %t; %expect_crash %run %t 2>&1 | FileCheck %s; %clangxx_gwp_asan %s -o %t -DTOUCH_GUARD_PAGE; %expect_crash %run %t 2>&1 | FileCheck %s requires: gwp_asan Passing signals come from the listed assertions, expected sanitizer reports, FileCheck patterns, configured lit substitutions, or successful suite configuration, depending on whether this file is a test source, helper, data input, or build configuration.
