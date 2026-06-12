# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/debug_double_free.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on ASan debug helper interfaces and report inspection; public sanitizer interface calls; expected diagnostics for double-free; observable calls such as malloc, fprintf, free, __asan_on_error, __asan_report_present.

Source notes/comments that clarify intent:
- If we use %p with MS CRTs, it comes out all upper case. Use %08x to get
- lowercase hex.
- Solaris libc omits the leading 0x.
- Disable stderr buffering. Needed on Windows.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
- `__attribute__`
- `__asan_on_error`
Runtime, libc, platform, or sanitizer APIs used:
- `malloc`
- `fprintf`
- `free`
- `__asan_on_error`
- `__asan_report_present`
- `__asan_get_report_address`
- `__asan_get_report_description`
- `__asan_get_report_dealloc_address`

## Control Flow
The lit harness has 1 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `sanitizer/asan_interface.h`, `stdio.h`, `stdlib.h`.
- Lit metadata: RUN=1.
- Compile-time symbols/macros observed: `_WIN32`, `_WIN64`, `PTR_FMT`, `_IONBF`, `ADDR`, `BOOM`, `__APPLE__`.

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
- `RUN: %clangxx_asan -O0 %s -o %t && not %run %t 2>&1 | FileCheck %s`
- FileCheck expectations include: `CHECK: heap_ptr: 0x[[ADDR:[0-9a-f]+]]`; `CHECK: report present`; `CHECK: addr: {{0x0*}}[[ADDR]]`; `CHECK: description: double-free`; `CHECK: is_dealloc: 1, addr_dealloc: 0x[[ADDR]], size_dealloc: 0`; `CHECK: AddressSanitizer: attempting double-free on {{0x0*}}[[ADDR]] in thread T0`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
