# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/atexit_stats.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on process-exit callback and sanitizer statistics behavior; observable calls such as malloc.

Source notes/comments that clarify intent:
- Make sure we report atexit stats.
- No atexit output in older versions of Android due to
- https://code.google.com/p/address-sanitizer/issues/detail?id=263

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `malloc`

## Control Flow
The lit harness has 2 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `stdlib.h`, `malloc.h`.
- Lit metadata: RUN=2, UNSUPPORTED=1.
- Compile-time symbols/macros observed: `__APPLE__`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- Allocator quarantine, redzone size, and interception options affect whether the expected access lands in poisoned shadow memory.

## Test/Build Signals
- `RUN: %clangxx_asan -O3 %s -o %t`
- `RUN: %env_asan_opts=atexit=1:print_stats=1 %run %t 2>&1 | FileCheck %s`
- `UNSUPPORTED: android`
- FileCheck expectations include: `CHECK: AddressSanitizer exit stats:`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
