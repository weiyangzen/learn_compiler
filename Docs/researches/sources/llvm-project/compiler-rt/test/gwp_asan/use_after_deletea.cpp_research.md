# Research: sources/llvm-project/compiler-rt/test/gwp_asan/use_after_deletea.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/gwp_asan/use_after_deletea.cpp` provokes array new/delete use-after-free reporting.

## Important APIs/Data Structures

Primary APIs/functions visible in the file: `new`, `delete`. File-local functions or entry points: `main`. Includes: `cstdlib`. Macros/data constants: no file-local macros. The most important observable checks are: GWP-ASan detected a memory error; Use After Free at 0x{{[a-f0-9]+}} (0 bytes into a 10-byte allocation.

## Control Flow

The test allocates memory, performs the lifetime or bounds violation under `main`, and expects GWP-ASan to trap and report the allocation/deallocation context. the interesting path is controlled by allocation lifetime and address arithmetic.

## Dependencies

This GWP-ASan test depends on `%clang_gwp_asan`/`%clangxx_gwp_asan`, Scudo with GWP-ASan enabled, POSIX/libc allocation APIs, and includes (`cstdlib`).

## Integration Points

It integrates with the guarded-pool allocator runtime and lit crash checking via `%expect_crash` and FileCheck diagnostics.

## Risks

The test relies on deterministic sampling (`GWP_ASAN_SampleRate=1` in suite config), guarded-page placement, and symbolization; allocator or platform changes can make the expected crash or stack text disappear.

## Test/Build Signals

Lit/build directives: %clangxx_gwp_asan %s -o %t; %expect_crash %run %t 2>&1 | FileCheck %s requires: gwp_asan Passing signals come from the listed assertions, expected sanitizer reports, FileCheck patterns, configured lit substitutions, or successful suite configuration, depending on whether this file is a test source, helper, data input, or build configuration.
