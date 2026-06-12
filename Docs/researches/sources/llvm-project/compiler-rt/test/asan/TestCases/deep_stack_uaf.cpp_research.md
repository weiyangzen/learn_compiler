# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/deep_stack_uaf.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on expected diagnostics for heap-use-after-free; observable calls such as free, malloc.

Source notes/comments that clarify intent:
- Check that we can store lots of stack frames if asked to.
- deep_free(x);
- The libcxxrt demangling procedure on FreeBSD 9.2 incorrectly appends
- extra 'E' characters to the end of template arguments; see:

## Important APIs/Data Structures
Key local definitions observed in the source:
- `free`
- `main`
Types declared in the file:
- `DeepFree`
Runtime, libc, platform, or sanitizer APIs used:
- `free`
- `malloc`

## Control Flow
The lit harness has 2 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `stdlib.h`, `stdio.h`.
- Lit metadata: RUN=2, REQUIRES=1.
- Compile-time symbols/macros observed: `ERROR`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.
- Allocator quarantine, redzone size, and interception options affect whether the expected access lands in poisoned shadow memory.

## Test/Build Signals
- `RUN: %clangxx_asan -O0 %s -o %t 2>&1`
- `RUN: %env_asan_opts=malloc_context_size=125:redzone=512 not %run %t 2>&1 | FileCheck %s`
- `REQUIRES: stable-runtime`
- FileCheck expectations include: `CHECK: {{.*ERROR: AddressSanitizer: heap-use-after-free on address}}`; `CHECK: {{DeepFree<36>|DeepFree<36E>}}`; `CHECK: {{DeepFree<98>|DeepFree<98E>}}`; `CHECK: {{DeepFree<115>|DeepFree<115E>}}`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
