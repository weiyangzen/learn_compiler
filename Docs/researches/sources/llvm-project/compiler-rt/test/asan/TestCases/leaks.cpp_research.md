# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/leaks.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on LeakSanitizer interaction through ASan test mode; observable calls such as atoi.

Source notes/comments that clarify intent:
- Test for LeakSanitizer+AddressSanitizer of different sizes.
- Bionic does not acutally allocate when n==0, hence
- there would not be a leak.
- Re-adjust n so the test can pass.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `__attribute__`
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `atoi`

## Control Flow
The lit harness has 5 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `cstdlib`, `thread`.
- Lit metadata: RUN=5, REQUIRES=1.
- Compile-time symbols/macros observed: `__ANDROID__`, `__BIONIC__`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- Allocator quarantine, redzone size, and interception options affect whether the expected access lands in poisoned shadow memory.

## Test/Build Signals
- `REQUIRES: leak-detection`
- `RUN: %clangxx_asan -O0 %s -o %t`
- `RUN: not %run %t 0 2>&1 | FileCheck %s`
- `RUN: not %run %t 1 2>&1 | FileCheck %s`
- `RUN: not %run %t 1000 2>&1 | FileCheck %s`
- `RUN: not %run %t 1000000 2>&1 | FileCheck %s`
- FileCheck expectations include: `CHECK: LeakSanitizer: detected memory leaks`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
