# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/contiguous_container_crash.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on contiguous-container annotation interfaces; public sanitizer interface calls; expected diagnostics for container-overflow; observable calls such as __sanitizer_annotate_contiguous_container, __sanitizer_annotate_double_ended_contiguous_container, assert, strcmp.

Source notes/comments that clarify intent:
- Test crash due to __sanitizer_annotate_contiguous_container.
- DOUBLE-CRASH-BEG: AddressSanitizer: container-overflow
- DOUBLE-CRASH-BEG: if you don't care about these errors you may set ASAN_OPTIONS=detect_container_overflow=0
- DOUBLE-CRASH-END: AddressSanitizer: container-overflow

## Important APIs/Data Structures
Key local definitions observed in the source:
- `TestCrash`
- `BadBounds`
- `UnalignedBadBounds`
- `OddAlignment`
- `OddAlignmentEnd`
- `DoubleEndedTestCrashBeg`
- `DoubleEndedTestCrashEnd`
- `DoubleEndedBadBounds`
- `DoubleEndedUnalignedBadBounds`
- `DoubleEndedOddAlignment`
- `DoubleEndedOddAlignmentEnd`
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `__sanitizer_annotate_contiguous_container`
- `__sanitizer_annotate_double_ended_contiguous_container`
- `assert`
- `strcmp`

## Control Flow
The lit harness has 18 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Container helper loops move logical begin/end positions, then verify poisoned and unpoisoned shadow bytes around the storage boundaries. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `assert.h`, `string.h`, `sanitizer/asan_interface.h`.
- Lit metadata: RUN=18.
- Compile-time symbols/macros observed: `CRASH`, `POISON`, `BAD`, `BOUNDS`, `UNALIGNED`, `DOUBLE`, `BEG`, `END`, `ASAN_OPTIONS`, `ERROR`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- Public sanitizer interface headers and runtime entry points exposed by compiler-rt.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.
- Libc or CRT implementation details can alter interceptor call paths and read sizes, especially under strict string checking.

## Test/Build Signals
- `RUN: %clangxx_asan -O %s -o %t`
- `RUN: not %run %t crash 2>&1 | FileCheck --check-prefix=CHECK-CRASH %s`
- `RUN: %env_asan_opts=poison_history_size=10000 not %run %t crash 2>&1 | FileCheck --check-prefix=CHECK-CRASH,POISON %s`
- `RUN: not %run %t bad-bounds 2>&1 | FileCheck --check-prefix=CHECK-BAD-BOUNDS %s`
- `RUN: not %run %t unaligned-bad-bounds 2>&1 | FileCheck --check-prefix=CHECK-UNALIGNED-BAD-BOUNDS %s --implicit-check-not="beg is not aligned by"`
- `RUN: not %run %t odd-alignment 2>&1 | FileCheck --check-prefix=CHECK-CRASH %s`
- `RUN: not %run %t odd-alignment-end 2>&1 | FileCheck --check-prefix=CHECK-CRASH %s`
- `RUN: %env_asan_opts=detect_container_overflow=0 %run %t crash`
- `RUN: not %run %t double-crash-beg 2>&1 | FileCheck --check-prefix=DOUBLE-CRASH-BEG %s`
- `RUN: not %run %t double-crash-end 2>&1 | FileCheck --check-prefix=DOUBLE-CRASH-END %s`
- `RUN: %env_asan_opts=poison_history_size=10000 not %run %t double-crash-beg 2>&1 | FileCheck --check-prefix=DOUBLE-CRASH-BEG,POISON %s`
- `RUN: %env_asan_opts=poison_history_size=10000 not %run %t double-crash-end 2>&1 | FileCheck --check-prefix=DOUBLE-CRASH-END,POISON %s`
- `RUN: not %run %t double-bad-bounds 2>&1 | FileCheck --check-prefix=DOUBLE-BAD-BOUNDS %s`
- `RUN: not %run %t double-unaligned-bad-bounds 2>&1 | FileCheck --check-prefix=DOUBLE-UNALIGNED-BAD-BOUNDS %s --implicit-check-not="beg is not aligned by"`
- `RUN: not %run %t double-odd-alignment 2>&1 | FileCheck --check-prefix=DOUBLE-CRASH-BEG %s`
- `RUN: not %run %t double-odd-alignment-end 2>&1 | FileCheck --check-prefix=DOUBLE-CRASH-END %s`
- `RUN: %env_asan_opts=detect_container_overflow=0 %run %t double-crash-beg`
- `RUN: %env_asan_opts=detect_container_overflow=0 %run %t double-crash-end`
- FileCheck expectations include: `CHECK-CRASH: AddressSanitizer: container-overflow`; `CHECK-CRASH: if you don't care about these errors you may set ASAN_OPTIONS=detect_container_overflow=0`; `CHECK-BAD-BOUNDS: ERROR: AddressSanitizer: bad parameters to __sanitizer_annotate_contiguous_container`; `CHECK-UNALIGNED-BAD-BOUNDS: ERROR: AddressSanitizer: bad parameters to __sanitizer_annotate_contiguous_container`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
