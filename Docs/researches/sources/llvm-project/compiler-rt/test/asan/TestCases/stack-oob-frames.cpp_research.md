# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/stack-oob-frames.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on expected diagnostics for stack-buffer-overflow.

Source notes/comments that clarify intent:
- MSVC doesn't support GCC style inline ASM

## Important APIs/Data Structures
Key local definitions observed in the source:
- `break_optimization`
- `Frame0`
- `Frame1`
- `Frame2`
- `Frame3`
- `main`

## Control Flow
The lit harness has 5 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Lit metadata: RUN=5, UNSUPPORTED=1.
- Compile-time symbols/macros observed: `CHECK0`, `CHECK1`, `CHECK2`, `CHECK3`, `MSVC`, `GCC`, `ASM`, `NOINLINE`, `NEXT`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.

## Test/Build Signals
- `RUN: %clangxx_asan -O1 %s -o %t`
- `RUN: not %run %t 0 2>&1 | FileCheck %s --check-prefix=CHECK0`
- `RUN: not %run %t 1 2>&1 | FileCheck %s --check-prefix=CHECK1`
- `RUN: not %run %t 2 2>&1 | FileCheck %s --check-prefix=CHECK2`
- `RUN: not %run %t 3 2>&1 | FileCheck %s --check-prefix=CHECK3`
- `UNSUPPORTED: msvc`
- FileCheck expectations include: `CHECK0: AddressSanitizer: stack-buffer-overflow`; `CHECK0: #0{{.*}}Frame0`; `CHECK0: #1{{.*}}Frame1`; `CHECK0: #2{{.*}}Frame2`; `CHECK0: #3{{.*}}Frame3`; `CHECK0: is located in stack of thread T0 at offset`; `CHECK0-NEXT: #0{{.*}}Frame0`; `CHECK1: AddressSanitizer: stack-buffer-overflow`; `CHECK1: is located in stack of thread T0 at offset`; `CHECK1-NEXT: #0{{.*}}Frame1`; plus 6 more.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
