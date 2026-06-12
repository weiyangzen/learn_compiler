# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/error_report_callback.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on public sanitizer interface calls; observable calls such as fprintf, __asan_set_error_report_callback, __asan_report_error.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `ErrorReportCallbackOneToZ`
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `fprintf`
- `__asan_set_error_report_callback`
- `__asan_report_error`

## Control Flow
The lit harness has 2 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `defines.h`, `sanitizer/asan_interface.h`, `stdio.h`.
- Lit metadata: RUN=2.
- Compile-time symbols/macros observed: `ABCDEF`, `EXTRACT_RETURN_ADDRESS`, `ERROR`, `GHIJKL`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- Public sanitizer interface headers and runtime entry points exposed by compiler-rt.

## Risks
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.

## Test/Build Signals
- `RUN: %clangxx_asan -O0 %s -o %t`
- `RUN: not %run %t 0 2>&1 | FileCheck %s`
- FileCheck expectations include: `CHECK: ABCDEF`; `CHECK: ERROR: AddressSanitizer`; `CHECK: GHIJKL`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
