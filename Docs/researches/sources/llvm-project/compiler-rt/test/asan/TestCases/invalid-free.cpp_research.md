# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/invalid-free.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on invalid free reporting; observable calls such as malloc, memset, free.

Source notes/comments that clarify intent:
- Also works if no malloc context is available.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `malloc`
- `memset`
- `free`

## Control Flow
The lit harness has 4 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `stdlib.h`, `string.h`.
- Lit metadata: RUN=4, REQUIRES=1.
- Compile-time symbols/macros observed: `MALLOC`, `CTX`, `BOOM`, `LINE`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- Allocator quarantine, redzone size, and interception options affect whether the expected access lands in poisoned shadow memory.

## Test/Build Signals
- `RUN: %clangxx_asan -O0 %s -o %t`
- `RUN: not %run %t 2>&1 | FileCheck %s --check-prefix=CHECK --check-prefix=MALLOC-CTX`
- `RUN: %env_asan_opts=malloc_context_size=0:fast_unwind_on_malloc=0 not %run %t 2>&1 | FileCheck %s`
- `RUN: %env_asan_opts=malloc_context_size=0:fast_unwind_on_malloc=1 not %run %t 2>&1 | FileCheck %s`
- `REQUIRES: stable-runtime`
- FileCheck expectations include: `CHECK: AddressSanitizer: attempting free on address{{.*}}in thread T0`; `CHECK: invalid-free.cpp:[[@LINE-2]]`; `CHECK: is located 5 bytes inside of 10-byte region`; `CHECK: allocated by thread T0 here:`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
