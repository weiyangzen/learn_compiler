# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/asan_lsan_deadlock.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on expected diagnostics for stack-buffer-overflow; observable calls such as sleep.

Source notes/comments that clarify intent:
- Test for potential deadlock in LeakSanitizer+AddressSanitizer.
- FIXME: Hangs for unknown reasons on all platforms. We can re-enable it when
- its either deterministic, or we solve the deadlock between asan and lsan.
- Safety mechanism: Turn infinite deadlock into finite test failure

## Important APIs/Data Structures
Key local definitions observed in the source:
- `Watchdog`
- `main`
- `t`
Runtime, libc, platform, or sanitizer APIs used:
- `sleep`

## Control Flow
The lit harness has 2 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `mutex`, `sanitizer/lsan_interface.h`, `stdio.h`, `thread`, `unistd.h`.
- Lit metadata: RUN=2, REQUIRES=1, UNSUPPORTED=1.
- Compile-time symbols/macros observed: `FIXME`, `OOB`, `NOT`, `SUMMARY`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.

## Test/Build Signals
- `REQUIRES: leak-detection`
- `RUN: %clangxx_asan -O0 %s -o %t`
- `RUN: %env_asan_opts=detect_leaks=1 not %run %t 2>&1 | FileCheck %s`
- `UNSUPPORTED: true`
- FileCheck expectations include: `CHECK: SUMMARY: AddressSanitizer: stack-buffer-overflow`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
