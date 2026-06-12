# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/debug_negative_size.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on ASan debug helper interfaces and report inspection; public sanitizer interface calls; expected diagnostics for negative-size-param; observable calls such as memset, __asan_on_error, __asan_report_present, fprintf, __asan_get_report_src_address.

Source notes/comments that clarify intent:
- Checks that the ASan debugging API for getting report information
- returns correct values for negative size parameter errors.
- Disable stderr buffering. Needed on Windows.
- Trigger negative-size-param

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
- `__attribute__`
Runtime, libc, platform, or sanitizer APIs used:
- `memset`
- `__asan_on_error`
- `__asan_report_present`
- `fprintf`
- `__asan_get_report_src_address`
- `__asan_get_report_dest_address`

## Control Flow
The lit harness has 1 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `sanitizer/asan_interface.h`, `stdio.h`, `string.h`.
- Lit metadata: RUN=1.
- Compile-time symbols/macros observed: `API`, `_IONBF`, `BOOM`, `_WIN32`, `_WIN64`, `PTR_FMT`, `__APPLE__`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- Public sanitizer interface headers and runtime entry points exposed by compiler-rt.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.

## Test/Build Signals
- `RUN: %clangxx_asan -O0 %s -o %t && not %run %t 2>&1 | FileCheck %s`
- FileCheck expectations include: `CHECK: report`; `CHECK: is_src: 0`; `CHECK: is_dest: 1, addr_dest: 0x{{[0-9a-f]+}}, size_dest+1: 0`; `CHECK: AddressSanitizer: negative-size-param`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
