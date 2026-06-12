# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/printf-1.c
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on printf-family interceptor validation; observable calls such as printf, snprintf.

Source notes/comments that clarify intent:
- Check that printf works fine under Asan.
- Check that snprintf works fine under Asan.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `printf`
- `snprintf`

## Control Flow
The lit harness has 4 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `stdio.h`.
- Lit metadata: RUN=4.
- Compile-time symbols/macros observed: `_WIN32`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.

## Test/Build Signals
- `RUN: %clang_asan -O2 %s -o %t`
- `RUN: %env_asan_opts=check_printf=1 %run %t 2>&1 | FileCheck %s`
- `RUN: %env_asan_opts=check_printf=0 %run %t 2>&1 | FileCheck %s`
- `RUN: %run %t 2>&1 | FileCheck %s`
- FileCheck expectations include: `CHECK: 0 12 1.239 34`; `CHECK: qwe`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
