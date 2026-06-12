# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/Linux/vfork.c

## Purpose

`sources/llvm-project/compiler-rt/test/hwasan/TestCases/Linux/vfork.c` checks HWASan behavior across vfork child/parent execution.

## Important APIs/Data Structures

Primary APIs/functions visible in the file: `__hwasan_tag_memory`, `__hwasan_print_shadow`, `__hwasan_test_shadow`, `vfork`. File-local functions or entry points: `main`. Includes: `assert.h`, `sys/types.h`, `sys/wait.h`, `unistd.h`, `stdio.h`, `sanitizer/hwasan_interface.h`. Macros/data constants: no file-local macros. The most important observable checks are: __hwasan_test_shadow(x, sizeof(x)) == -1; vfork().

## Control Flow

The test enters through `main`, sets up allocations, mappings, threads, fork/context state, or tagged pointers, then verifies HWASan behavior through assertions, RSS checks, or expected diagnostics. notable literals or tokens include `hwaddress`.

## Dependencies

This HWASan test depends on `%clang_hwasan`, HWAddressSanitizer runtime support, target OS/kernel behavior, and includes (`assert.h`, `sys/types.h`, `sys/wait.h`, `unistd.h`, `stdio.h`, `sanitizer/hwasan_interface.h`).

## Integration Points

It integrates with HWASan tag instrumentation, allocator interceptors, platform-specific lit features, and FileCheck or assertion-based diagnostics.

## Risks

HWASan tests are sensitive to pointer-tagging support, kernel behavior, allocator alignment, thread/fork semantics, and shadow-memory layout; platform drift can create flakes or missed reports.

## Test/Build Signals

Lit/build directives: %clang_hwasan -O0 %s -o %t && %run %t 2>&1 requires: aarch64-target-arch || x86_64-target-arch || riscv64-target-arch; pointer-tagging Passing signals come from the listed assertions, expected sanitizer reports, FileCheck patterns, configured lit substitutions, or successful suite configuration, depending on whether this file is a test source, helper, data input, or build configuration.
