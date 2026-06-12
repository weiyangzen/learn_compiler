# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/memset_test.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on memory function interceptor behavior; public sanitizer interface calls; expected diagnostics for use-after-poison, negative-size-param; observable calls such as malloc, __asan_poison_memory_region, memset, assert, memcpy.

Source notes/comments that clarify intent:
- Test that large memset/memcpy/memmove check the entire range.
- On Mac, memmove and memcpy are the same. Accept either one.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `malloc`
- `__asan_poison_memory_region`
- `memset`
- `assert`
- `memcpy`
- `memmove`
- `free`

## Control Flow
The lit harness has 17 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `assert.h`, `string.h`, `stdlib.h`, `stdio.h`, `sanitizer/asan_interface.h`.
- Lit metadata: RUN=17.
- Compile-time symbols/macros observed: `DTEST_MEMSET`, `MEMSET`, `DTEST_MEMCPY`, `MEMCPY`, `DTEST_MEMMOVE`, `MEMMOVE`, `DTEST_MEMCPY_SIZE_OVERFLOW`, `MEMCPY_SIZE_OVERFLOW`, `TEST_MEMSET`, `TEST_MEMCPY`, `TEST_MEMMOVE`, `TEST_MEMCPY_SIZE_OVERFLOW`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- Public sanitizer interface headers and runtime entry points exposed by compiler-rt.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.
- Allocator quarantine, redzone size, and interception options affect whether the expected access lands in poisoned shadow memory.

## Test/Build Signals
- `RUN: %clangxx_asan -O0 -DTEST_MEMSET %s -o %t && not %run %t 2>&1 | \`
- `RUN: FileCheck %s --check-prefix=CHECK-MEMSET`
- `RUN: %clangxx_asan -O1 -DTEST_MEMSET %s -o %t && not %run %t 2>&1 | \`
- `RUN: %clangxx_asan -O2 -DTEST_MEMSET %s -o %t && not %run %t 2>&1 | \`
- `RUN: %clangxx_asan -O3 -DTEST_MEMSET %s -o %t && not %run %t 2>&1 | \`
- `RUN: %clangxx_asan -O0 -DTEST_MEMCPY %s -o %t && not %run %t 2>&1 | \`
- `RUN: FileCheck %s --check-prefix=CHECK-MEMCPY`
- `RUN: %clangxx_asan -O1 -DTEST_MEMCPY %s -o %t && not %run %t 2>&1 | \`
- `RUN: %clangxx_asan -O2 -DTEST_MEMCPY %s -o %t && not %run %t 2>&1 | \`
- `RUN: %clangxx_asan -O3 -DTEST_MEMCPY %s -o %t && not %run %t 2>&1 | \`
- `RUN: %clangxx_asan -O0 -DTEST_MEMMOVE %s -o %t && not %run %t 2>&1 | \`
- `RUN: FileCheck %s --check-prefix=CHECK-MEMMOVE`
- `RUN: %clangxx_asan -O1 -DTEST_MEMMOVE %s -o %t && not %run %t 2>&1 | \`
- `RUN: %clangxx_asan -O2 -DTEST_MEMMOVE %s -o %t && not %run %t 2>&1 | \`
- `RUN: %clangxx_asan -O3 -DTEST_MEMMOVE %s -o %t && not %run %t 2>&1 | \`
- `RUN: %clangxx_asan -O2 -DTEST_MEMCPY_SIZE_OVERFLOW %s -o %t && not %run %t 2>&1 | \`
- `RUN: FileCheck %s --check-prefix=CHECK-MEMCPY_SIZE_OVERFLOW`
- FileCheck expectations include: `CHECK-MEMSET: AddressSanitizer: use-after-poison on address`; `CHECK-MEMSET: in {{.*}}memset`; `CHECK-MEMCPY: AddressSanitizer: use-after-poison on address`; `CHECK-MEMCPY: in {{.*(memmove|memcpy)}}`; `CHECK-MEMMOVE: AddressSanitizer: use-after-poison on address`; `CHECK-MEMMOVE: in {{.*(memmove|memcpy)}}`; `CHECK-MEMCPY_SIZE_OVERFLOW: AddressSanitizer: negative-size-param: (size=-1)`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
