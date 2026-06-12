# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/printf-5.c
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on printf-family interceptor validation; expected diagnostics for stack-buffer-overflow; observable calls such as printf.

Source notes/comments that clarify intent:
- We need replace_intrin=0 to avoid reporting errors in memcpy.
- FIXME: printf is not intercepted on Windows yet.
- FIXME: The test is flaky after build bot upgrade. #97515
- Check that format string is sanitized.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `printf`

## Control Flow
The lit harness has 4 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `stdio.h`, `string.h`.
- Lit metadata: RUN=4, UNSUPPORTED=1, XFAIL=1.
- Compile-time symbols/macros observed: `OFF`, `FIXME`, `NOT`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.

## Test/Build Signals
- `RUN: %clang_asan -Wno-excess-initializers -O2 %s -o %t`
- `RUN: %env_asan_opts=replace_intrin=0:check_printf=1 not %run %t 2>&1 | FileCheck --check-prefix=CHECK-ON %s`
- `RUN: %env_asan_opts=replace_intrin=0:check_printf=0 %run %t 2>&1 | FileCheck --check-prefix=CHECK-OFF %s`
- `RUN: %env_asan_opts=replace_intrin=0 not %run %t 2>&1 | FileCheck --check-prefix=CHECK-ON %s`
- `XFAIL: target={{.*windows-(msvc.*|gnu)}}`
- `UNSUPPORTED: android`
- FileCheck expectations include: `CHECK-ON: stack-buffer-overflow`; `CHECK-ON-NOT: 0 12 1.239 34`; `CHECK-OFF: 0`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
