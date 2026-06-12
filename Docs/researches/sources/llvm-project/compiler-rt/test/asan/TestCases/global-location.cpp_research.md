# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/global-location.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on global variable poisoning, symbolization, and initialization diagnostics; expected diagnostics for global-buffer-overflow; observable calls such as memset.

Source notes/comments that clarify intent:
- COFF doesn't support debuginfo for globals. For the non-debuginfo tests, see global-location-nodebug.cpp.
- FIXME: Investigate failure on MinGW
- atos doesn't show source line numbers for global variables.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
Types declared in the file:
- `C`
Runtime, libc, platform, or sanitizer APIs used:
- `memset`

## Control Flow
The lit harness has 5 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `string.h`.
- Lit metadata: RUN=5, UNSUPPORTED=1, XFAIL=2.
- Compile-time symbols/macros observed: `GLOB`, `CLASS_STATIC`, `FUNC_STATIC`, `LITERAL`, `COFF`, `FIXME`, `LINE`, `SUMMARY`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.

## Test/Build Signals
- `RUN: %clangxx_asan -g -O2 %s -o %t`
- `RUN: not %run %t g 2>&1 | FileCheck %s --check-prefix=CHECK --check-prefix=GLOB`
- `RUN: not %run %t c 2>&1 | FileCheck %s --check-prefix=CHECK --check-prefix=CLASS_STATIC`
- `RUN: not %run %t f 2>&1 | FileCheck %s --check-prefix=CHECK --check-prefix=FUNC_STATIC`
- `RUN: not %run %t l 2>&1 | FileCheck %s --check-prefix=CHECK --check-prefix=LITERAL`
- `XFAIL: target={{.*windows-msvc.*}}`
- `XFAIL: target={{.*-windows-gnu}}`
- `UNSUPPORTED: darwin`
- FileCheck expectations include: `CHECK: AddressSanitizer: global-buffer-overflow`; `CHECK: SUMMARY: AddressSanitizer: global-buffer-overflow`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
