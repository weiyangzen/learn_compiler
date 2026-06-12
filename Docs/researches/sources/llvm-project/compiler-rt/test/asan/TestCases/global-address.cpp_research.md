# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/global-address.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on global variable poisoning, symbolization, and initialization diagnostics; public sanitizer interface calls; observable calls such as __sanitizer_get_allocated_size.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `__sanitizer_get_allocated_size`

## Control Flow
The lit harness has 2 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `sanitizer/allocator_interface.h`.
- Lit metadata: RUN=2.
- Compile-time symbols/macros observed: `NOT`, `DEADLYSIGNAL`, `SUMMARY`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- Public sanitizer interface headers and runtime entry points exposed by compiler-rt.

## Risks
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.

## Test/Build Signals
- `RUN: %clangxx_asan -o %t %s`
- `RUN: not %run %t 2>&1 | FileCheck %s`
- FileCheck expectations include: `CHECK: AddressSanitizer: attempting to call __sanitizer_get_allocated_size() for pointer which is not owned`; `CHECK-NOT: AddressSanitizer:DEADLYSIGNAL`; `CHECK: SUMMARY: AddressSanitizer: bad-__sanitizer_get_allocated_size`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
