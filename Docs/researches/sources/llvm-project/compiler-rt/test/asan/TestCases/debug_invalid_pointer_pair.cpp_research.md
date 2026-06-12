# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/debug_invalid_pointer_pair.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on ASan debug helper interfaces and report inspection; public sanitizer interface calls; expected diagnostics for invalid-pointer-pair; observable calls such as malloc, fprintf, free, __asan_on_error, __asan_report_present.

Source notes/comments that clarify intent:
- Checks that the ASan debugging API for getting report information
- returns correct values for invalid pointer pairs.
- If we use %p with MS CRTs, it comes out all upper case. Use %08x to get
- lowercase hex.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
- `__attribute__`
Runtime, libc, platform, or sanitizer APIs used:
- `malloc`
- `fprintf`
- `free`
- `__asan_on_error`
- `__asan_report_present`
- `__asan_get_report_first_address`
- `__asan_get_report_second_address`

## Control Flow
The lit harness has 1 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `sanitizer/asan_interface.h`, `stdio.h`, `stdlib.h`.
- Lit metadata: RUN=1, UNSUPPORTED=1.
- Compile-time symbols/macros observed: `API`, `MSVC`, `_WIN32`, `_WIN64`, `PTR_FMT`, `_IONBF`, `ADDR1`, `ADDR2`, `BOOM`, `__APPLE__`, `ERROR`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- Public sanitizer interface headers and runtime entry points exposed by compiler-rt.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.
- Allocator quarantine, redzone size, and interception options affect whether the expected access lands in poisoned shadow memory.

## Test/Build Signals
- `UNSUPPORTED: MSVC`
- `RUN: %clangxx_asan -O0 %s -o %t -mllvm -asan-detect-invalid-pointer-pair && %env_asan_opts=detect_invalid_pointer_pairs=1 not %run %t 2>&1 | FileCheck %s`
- FileCheck expectations include: `CHECK: p: 0x[[ADDR1:[0-9a-f]+]]`; `CHECK: q: 0x[[ADDR2:[0-9a-f]+]]`; `CHECK: report`; `CHECK: is_first: 1, addr_first: 0x[[ADDR1]], size_first: 0`; `CHECK: is_second: 1, addr_second: 0x[[ADDR2]], size_second: 0`; `CHECK: ERROR: AddressSanitizer: invalid-pointer-pair`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
