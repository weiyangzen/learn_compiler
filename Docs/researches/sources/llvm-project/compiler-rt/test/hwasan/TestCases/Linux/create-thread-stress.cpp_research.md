# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/Linux/create-thread-stress.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/hwasan/TestCases/Linux/create-thread-stress.cpp` stress-tests HWASan thread creation and teardown.

## Important APIs/Data Structures

Primary APIs/functions visible in the file: `new`, `fork`, `fprintf`. File-local functions or entry points: `Thread`, `run`, `main`. Includes: `thread`, `vector`, `sys/types.h`, `sys/wait.h`, `unistd.h`, `stdio.h`. Macros/data constants: no file-local macros. The most important observable checks are: pid; !WIFEXITED(wstatus) || WEXITSTATUS(wstatus).

## Control Flow

The test enters through `Thread`, sets up allocations, mappings, threads, fork/context state, or tagged pointers, then verifies HWASan behavior through assertions, RSS checks, or expected diagnostics. notable literals or tokens include `failed at iteration %d / %d\n`.

## Dependencies

This HWASan test depends on `%clang_hwasan`, HWAddressSanitizer runtime support, target OS/kernel behavior, and includes (`thread`, `vector`, `sys/types.h`, `sys/wait.h`, `unistd.h`, `stdio.h`).

## Integration Points

It integrates with HWASan tag instrumentation, allocator interceptors, platform-specific lit features, and FileCheck or assertion-based diagnostics.

## Risks

HWASan tests are sensitive to pointer-tagging support, kernel behavior, allocator alignment, thread/fork semantics, and shadow-memory layout; platform drift can create flakes or missed reports.

## Test/Build Signals

Lit/build directives: %clangxx_hwasan -DREUSE=0 %s -pthread -O2 -o %t && %run %t 2>&1; %clangxx_hwasan -DREUSE=1 %s -pthread -O2 -o %t_reuse && %run %t_reuse 2>&1 No explicit REQUIRES/UNSUPPORTED/XFAIL marker is present in this file. Passing signals come from the listed assertions, expected sanitizer reports, FileCheck patterns, configured lit substitutions, or successful suite configuration, depending on whether this file is a test source, helper, data input, or build configuration.
