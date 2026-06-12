# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/printf-m.c
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on printf-family interceptor validation; expected diagnostics for stack-buffer-overflow; observable calls such as printf.

Source notes/comments that clarify intent:
- FIXME: printf is not intercepted on Windows yet.
- Test that %m does not consume an argument. If it does, %s would apply to
- the 5-character buffer, resulting in a stack-buffer-overflow report.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `printf`

## Control Flow
The lit harness has 1 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result.

## Dependencies
- Headers: `stdio.h`.
- Lit metadata: RUN=1, UNSUPPORTED=1.
- Compile-time symbols/macros observed: `FIXME`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.

## Test/Build Signals
- `RUN: %clang_asan -O2 %s -o %t && %run %t`
- `UNSUPPORTED: target={{.*windows-msvc.*}}`

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
