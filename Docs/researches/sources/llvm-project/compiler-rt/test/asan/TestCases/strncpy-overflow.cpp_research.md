# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/strncpy-overflow.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on libc string interceptor behavior and strict string checks; observable calls such as malloc, strcpy, strncpy.

Source notes/comments that clarify intent:
- We need a way to prevent the optimize from eliminating the
- strncpy below (which otherwises writes to dead storage).  We
- need the read to be out-of-line to prevent memory forwarding
- from making the memory dead again.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `sink_memory`
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `malloc`
- `strcpy`
- `strncpy`

## Control Flow
The lit harness has 4 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `defines.h`, `stdlib.h`, `string.h`.
- Lit metadata: RUN=4, REQUIRES=2.
- Compile-time symbols/macros observed: `ATTRIBUTE_NOINLINE`, `BOOM`, `WRITE`, `LINE`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- Allocator quarantine, redzone size, and interception options affect whether the expected access lands in poisoned shadow memory.
- Libc or CRT implementation details can alter interceptor call paths and read sizes, especially under strict string checking.

## Test/Build Signals
- `RUN: %clangxx_asan -O0 %s -o %t && not %run %t 2>&1 | FileCheck %s`
- `RUN: %clangxx_asan -O1 %s -o %t && not %run %t 2>&1 | FileCheck %s`
- `RUN: %clangxx_asan -O2 %s -o %t && not %run %t 2>&1 | FileCheck %s`
- `RUN: %clangxx_asan -O3 %s -o %t && not %run %t 2>&1 | FileCheck %s`
- `REQUIRES: compiler-rt-optimized`
- `REQUIRES: stable-runtime`
- FileCheck expectations include: `CHECK: {{WRITE of size 10 at 0x.* thread T0}}`; `CHECK: {{    #0 0x.* in .*strncpy}}`; `CHECK: {{    #1 0x.* in main .*strncpy-overflow.cpp:}}[[@LINE-3]]`; `CHECK: {{0x.* is located 0 bytes after 9-byte region}}`; `CHECK: {{allocated by thread T0 here:}}`; `CHECK: {{    #0 0x.* in .*malloc}}`; `CHECK: {{    #[1-3] 0x.* in main .*strncpy-overflow.cpp:}}[[@LINE-8]]`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
