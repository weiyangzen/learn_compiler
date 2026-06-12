# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/disable_container_overflow_checks.c
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on contiguous-container annotation interfaces; public sanitizer interface calls; expected diagnostics for container-overflow; observable calls such as __sanitizer_annotate_contiguous_container, printf.

Source notes/comments that clarify intent:
- Test crash gives guidance on -D__SANITIZER_DISABLE_CONTAINER_OVERFLOW__ and
- ASAN_OPTIONS=detect_container_overflow=0
- Test overflow checks can be disabled at runtime with
- Illustrate use of -D__SANITIZER_DISABLE_CONTAINER_OVERFLOW__ flag to suppress

## Important APIs/Data Structures
Key local definitions observed in the source:
- `TestCrash`
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `__sanitizer_annotate_contiguous_container`
- `printf`

## Control Flow
The lit harness has 5 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Container helper loops move logical begin/end positions, then verify poisoned and unpoisoned shadow bytes around the storage boundaries. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `assert.h`, `stdio.h`, `string.h`, `sanitizer/common_interface_defs.h`.
- Lit metadata: RUN=5.
- Compile-time symbols/macros observed: `D__SANITIZER_DISABLE_CONTAINER_OVERFLOW__`, `ASAN_OPTIONS`, `CRASH`, `NOCRASH`, `MSVC`, `__SANITIZE_ADDRESS__`, `__SANITIZER_DISABLE_CONTAINER_OVERFLOW__`, `NOT`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- Public sanitizer interface headers and runtime entry points exposed by compiler-rt.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.

## Test/Build Signals
- `RUN: %clang_asan -O %s -o %t`
- `RUN: not %run %t 2>&1 | FileCheck --check-prefix=CHECK-CRASH %s`
- `RUN: %env_asan_opts=detect_container_overflow=0 %run %t 2>&1 | FileCheck --check-prefix=CHECK-NOCRASH %s`
- `RUN: %if !MSVC %{ %clang_asan -D__SANITIZER_DISABLE_CONTAINER_OVERFLOW__ -O %s -o %t-no-overflow %}`
- `RUN: %if !MSVC %{ %run %t-no-overflow 2>&1 | FileCheck --check-prefix=CHECK-NOCRASH %s %}`
- FileCheck expectations include: `CHECK-CRASH: AddressSanitizer: container-overflow`; `CHECK-CRASH: ASAN_OPTIONS=detect_container_overflow=0`; `CHECK-CRASH: __SANITIZER_DISABLE_CONTAINER_OVERFLOW__`; `CHECK-NOCRASH-NOT: AddressSanitizer: container-overflow`; `CHECK-NOCRASH-NOT: ASAN_OPTIONS=detect_container_overflow=0`; `CHECK-NOCRASH-NOT: __SANITIZER_DISABLE_CONTAINER_OVERFLOW__`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
