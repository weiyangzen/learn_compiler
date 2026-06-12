# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/load_and_store_n.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on expected diagnostics for global-buffer-overflow; observable calls such as memcpy.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `UNALIGNED_LOAD`
- `UNALIGNED_STORE`
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `memcpy`

## Control Flow
The lit harness has 8 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `sanitizer/asan_interface.h`, `stdlib.h`, `string.h`.
- Lit metadata: RUN=8.
- Compile-time symbols/macros observed: `CHECK_0_BYTES`, `CHECK_1_BYTES`, `ERROR`, `ADDR`, `UNALIGNED_LOAD`, `UNALIGNED_STORE`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.

## Test/Build Signals
- `RUN: %clangxx_asan -O2 -fsanitize-address-outline-instrumentation %s -o %t`
- `RUN: not %run %t A 2>&1 | FileCheck %s --check-prefix=CHECK_0_BYTES`
- `RUN: not %run %t B 2>&1 | FileCheck %s --check-prefix=CHECK_0_BYTES`
- `RUN: not %run %t C 2>&1 | FileCheck %s --check-prefix=CHECK_1_BYTES`
- `RUN: not %run %t D 2>&1 | FileCheck %s --check-prefix=CHECK_1_BYTES`
- `RUN: %clangxx_asan -O2 -fsanitize-address-outline-instrumentation %s -o %t \`
- `RUN: -mllvm -asan-recover=1`
- `RUN: -mllvm -asan-force-experiment=42`
- FileCheck expectations include: `CHECK_0_BYTES: ERROR: AddressSanitizer: global-buffer-overflow on address [[ADDR:.*]] at`; `CHECK_0_BYTES: [[ADDR]] is located 0 bytes after`; `CHECK_1_BYTES: ERROR: AddressSanitizer: global-buffer-overflow on address [[ADDR:.*]] at`; `CHECK_1_BYTES: [[ADDR]] is located 1 bytes after`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
