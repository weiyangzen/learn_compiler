# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/large_func_test.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on expected diagnostics for heap-buffer-overflow.

Source notes/comments that clarify intent:
- Issue #108194: Incomplete .debug_line at -O1 and above.
- atos incorrectly extracts the symbol name for the static functions on
- Darwin.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `LargeFunction`
- `main`

## Control Flow
The lit harness has 4 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `defines.h`, `stdlib.h`.
- Lit metadata: RUN=4, REQUIRES=1, XFAIL=1.
- Compile-time symbols/macros observed: `ATTRIBUTE_NOINLINE`, `ERROR`, `READ`, `LINE`, `NEXT`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.
- Allocator quarantine, redzone size, and interception options affect whether the expected access lands in poisoned shadow memory.

## Test/Build Signals
- `RUN: %clangxx_asan -O0 %s -o %t && not %run %t 2>&1 | FileCheck %s --check-prefix=CHECK-%os --check-prefix=CHECK`
- `RUN: %clangxx_asan -O1 %s -o %t && not %run %t 2>&1 | FileCheck %s --check-prefix=CHECK-%os --check-prefix=CHECK`
- `RUN: %clangxx_asan -O2 %s -o %t && not %run %t 2>&1 | FileCheck %s --check-prefix=CHECK-%os --check-prefix=CHECK`
- `RUN: %clangxx_asan -O3 %s -o %t && not %run %t 2>&1 | FileCheck %s --check-prefix=CHECK-%os --check-prefix=CHECK`
- `REQUIRES: stable-runtime`
- `XFAIL: target={{.*sparc.*}}`
- FileCheck expectations include: `CHECK: {{.*ERROR: AddressSanitizer: heap-buffer-overflow on address}}`; `CHECK: {{0x.* at pc 0x.* bp 0x.* sp 0x.*}}`; `CHECK: {{READ of size 4 at 0x.* thread T0}}`; `CHECK-Linux: {{#0 0x.* in LargeFunction.*large_func_test.cpp:}}[[@LINE-3]]`; `CHECK-SunOS: {{#0 0x.* in LargeFunction.*large_func_test.cpp:}}[[@LINE-4]]`; `CHECK-Windows: {{#[0-1] 0x.* in LargeFunction.*large_func_test.cpp:}}[[@LINE-5]]`; `CHECK-FreeBSD: {{#0 0x.* in LargeFunction.*large_func_test.cpp:}}[[@LINE-6]]`; `CHECK-Darwin: {{#0 0x.* in .*LargeFunction.*large_func_test.cpp}}:[[@LINE-7]]`; `CHECK: {{    #[1-2] 0x.* in main .*large_func_test.cpp:}}[[@LINE-1]]`; `CHECK: {{0x.* is located 12 bytes after 400-byte region}}`; plus 7 more.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
