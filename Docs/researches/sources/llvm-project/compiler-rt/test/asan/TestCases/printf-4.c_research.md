# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/printf-4.c
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on printf-family interceptor validation; expected diagnostics for stack-buffer-overflow; observable calls such as sprintf.

Source notes/comments that clarify intent:
- FIXME: sprintf is not intercepted on Windows yet. But this test can
- pass if sprintf calls memmove, which is intercepted, so we can't XFAIL it.
- Check that size of output buffer is sanitized.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `sprintf`

## Control Flow
The lit harness has 3 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `stdio.h`.
- Lit metadata: RUN=3, UNSUPPORTED=1.
- Compile-time symbols/macros observed: `FIXME`, `NOT`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.

## Test/Build Signals
- `RUN: %clang_asan -O2 %s -o %t`
- `RUN: %env_asan_opts=check_printf=1 not %run %t 2>&1 | FileCheck --check-prefix=CHECK-ON %s`
- `RUN: not %run %t 2>&1 | FileCheck --check-prefix=CHECK-ON %s`
- `UNSUPPORTED: target={{.*windows-msvc.*}}`
- FileCheck expectations include: `CHECK-ON: before sprintf`; `CHECK-ON-NOT: after sprintf`; `CHECK-ON: stack-buffer-overflow`; `CHECK-ON-NOT: 0 12 1.239 34`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
