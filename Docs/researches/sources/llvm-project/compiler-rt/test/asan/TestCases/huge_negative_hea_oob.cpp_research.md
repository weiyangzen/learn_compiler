# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/huge_negative_hea_oob.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on observable calls such as malloc, memset, free.

Source notes/comments that clarify intent:
- Check that we can find huge buffer overflows before.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `malloc`
- `memset`
- `free`

## Control Flow
The lit harness has 2 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `stdlib.h`, `string.h`.
- Lit metadata: RUN=2.
- Compile-time symbols/macros observed: `BOOOM`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- Allocator quarantine, redzone size, and interception options affect whether the expected access lands in poisoned shadow memory.

## Test/Build Signals
- `RUN: %clangxx_asan %s -o %t && not %run %t 2>&1 | FileCheck %s`
- `RUN: %clangxx_asan -O %s -o %t && not %run %t 2>&1 | FileCheck %s`
- FileCheck expectations include: `CHECK: is located 4000 bytes before`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
