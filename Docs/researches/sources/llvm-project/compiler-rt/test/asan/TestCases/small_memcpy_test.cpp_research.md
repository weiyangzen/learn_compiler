# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/small_memcpy_test.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on memory function interceptor behavior; public sanitizer interface calls; expected diagnostics for use-after-poison; observable calls such as assert, atoi, fprintf, __asan_poison_memory_region, memcpy.

Source notes/comments that clarify intent:
- Test that small memcpy works correctly.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `assert`
- `atoi`
- `fprintf`
- `__asan_poison_memory_region`
- `memcpy`

## Control Flow
The lit harness has 7 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `assert.h`, `string.h`, `stdlib.h`, `stdio.h`, `sanitizer/asan_interface.h`.
- Lit metadata: RUN=7, REQUIRES=1.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- Public sanitizer interface headers and runtime entry points exposed by compiler-rt.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.

## Test/Build Signals
- `RUN: %clangxx_asan %s -o %t`
- `RUN: not %run %t 8 24 2>&1 | FileCheck %s --check-prefix=CHECK`
- `RUN: not %run %t 16 32 2>&1 | FileCheck %s --check-prefix=CHECK`
- `RUN: not %run %t 24 40 2>&1 | FileCheck %s --check-prefix=CHECK`
- `RUN: not %run %t 32 48 2>&1 | FileCheck %s --check-prefix=CHECK`
- `RUN: not %run %t 40 56 2>&1 | FileCheck %s --check-prefix=CHECK`
- `RUN: not %run %t 48 64 2>&1 | FileCheck %s --check-prefix=CHECK`
- `REQUIRES: shadow-scale-3`
- FileCheck expectations include: `CHECK: AddressSanitizer: use-after-poison`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
