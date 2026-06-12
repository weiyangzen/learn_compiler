# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/set_shadow_test.c
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on shadow memory mapping and poisoning behavior; public sanitizer interface calls; expected diagnostics for stack-buffer-overflow, stack-use-after-return; observable calls such as __asan_set_shadow_00, __asan_set_shadow_01, __asan_set_shadow_02, __asan_set_shadow_03, __asan_set_shadow_04.

Source notes/comments that clarify intent:
- X00-NOT: AddressSanitizer
- X00: PASS
- X01: AddressSanitizer: stack-buffer-overflow
- X01: [01]

## Important APIs/Data Structures
Key local definitions observed in the source:
- `f`
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `__asan_set_shadow_00`
- `__asan_set_shadow_01`
- `__asan_set_shadow_02`
- `__asan_set_shadow_03`
- `__asan_set_shadow_04`
- `__asan_set_shadow_05`
- `__asan_set_shadow_06`
- `__asan_set_shadow_07`
- `__asan_set_shadow_f1`
- `__asan_set_shadow_f2`
- `__asan_set_shadow_f3`
- `__asan_set_shadow_f5`
- `__asan_set_shadow_f8`
- `__asan_get_shadow_mapping`
- `assert`
- `malloc`
- `printf`

## Control Flow
The lit harness has 7 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result.

## Dependencies
- Headers: `assert.h`, `sanitizer/asan_interface.h`, `stddef.h`, `stdio.h`, `stdlib.h`.
- Lit metadata: RUN=7.
- Compile-time symbols/macros observed: `X00`, `XF1`, `XF2`, `XF3`, `XF5`, `XF8`, `NOT`, `PASS`, `X01`, `X02`, `X03`, `X04`, `X05`, `X06`, `X07`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- Public sanitizer interface headers and runtime entry points exposed by compiler-rt.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.
- Allocator quarantine, redzone size, and interception options affect whether the expected access lands in poisoned shadow memory.

## Test/Build Signals
- `RUN: %clang_asan -O0 %s -o %t`
- `RUN: %run %t 0x00 2>&1 | FileCheck %s -check-prefix=X00`
- `RUN: not %run %t 0xf1 2>&1 | FileCheck %s -check-prefix=XF1`
- `RUN: not %run %t 0xf2 2>&1 | FileCheck %s -check-prefix=XF2`
- `RUN: not %run %t 0xf3 2>&1 | FileCheck %s -check-prefix=XF3`
- `RUN: not %run %t 0xf5 2>&1 | FileCheck %s -check-prefix=XF5`
- `RUN: not %run %t 0xf8 2>&1 | FileCheck %s -check-prefix=XF8`

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
