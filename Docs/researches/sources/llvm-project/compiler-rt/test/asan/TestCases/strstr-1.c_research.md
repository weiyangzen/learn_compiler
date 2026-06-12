# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/strstr-1.c
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on libc string interceptor behavior and strict string checks; public sanitizer interface calls; observable calls such as __asan_poison_memory_region, strstr, assert.

Source notes/comments that clarify intent:
- Test haystack overflow in strstr function
- Test intercept_strstr asan option
- Disable other interceptors because strlen may be called inside strstr

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `__asan_poison_memory_region`
- `strstr`
- `assert`

## Control Flow
The lit harness has 2 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `assert.h`, `string.h`, `sanitizer/asan_interface.h`.
- Lit metadata: RUN=2.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- Public sanitizer interface headers and runtime entry points exposed by compiler-rt.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- Libc or CRT implementation details can alter interceptor call paths and read sizes, especially under strict string checking.

## Test/Build Signals
- `RUN: %clang_asan %s -o %t && %env_asan_opts=strict_string_checks=true not %run %t 2>&1 | FileCheck %s`
- `RUN: %env_asan_opts=intercept_strstr=false:replace_str=false %run %t 2>&1`
- FileCheck expectations include: `CHECK: 's1'{{.*}} <== Memory access at offset {{[0-9]+}} {{partially overflows this variable|is inside this variable}}`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
