# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/scariness_score_test.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on public sanitizer interface calls; expected diagnostics for heap-buffer-overflow, stack-buffer-overflow, stack-use-after-return, use-after-poison, heap-use-after-free, double-free, alloc-dealloc-mismatch, bad-free, global-buffer-overflow, memcpy-param-overlap; observable calls such as HeapBuferOverflow, HeapUseAfterFree, __asan_poison_memory_region, __asan_get_shadow_mapping, atoi.

Source notes/comments that clarify intent:
- Test how we produce the scariness score.
- UAR Mode: runtime
- Case 26 loads a __asan_poison_memory_region-poisoned local variable, which is
- only instrumented when StackSafetyAnalysis is disabled.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `HeapBuferOverflow`
- `HeapUseAfterFree`
- `StackBufferOverflow`
- `StackUseAfterReturn`
- `DoubleFree`
- `StackOverflow`
- `UseAfterPoison`
- `main`
Types declared in the file:
- `ReadOrWrite`
- `S32`
- `T`
Runtime, libc, platform, or sanitizer APIs used:
- `HeapBuferOverflow`
- `HeapUseAfterFree`
- `__asan_poison_memory_region`
- `__asan_get_shadow_mapping`
- `atoi`
- `fprintf`
- `free`
- `malloc`
- `memcpy`
- `abort`

## Control Flow
The lit harness has 32 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `stdlib.h`, `stdio.h`, `string.h`, `algorithm`, `sanitizer/asan_interface.h`.
- Lit metadata: RUN=32, REQUIRES=1, UNSUPPORTED=1.
- Compile-time symbols/macros observed: `UAR`, `OSX`, `GNU`, `CHECK1`, `CHECK2`, `CHECK3`, `CHECK4`, `CHECK5`, `CHECK6`, `CHECK7`, `CHECK8`, `CHECK9`, `CHECK10`, `CHECK11`, `CHECK12`, `CHECK13`.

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
- `RUN: %clangxx_asan -O0 -mllvm -asan-use-stack-safety=0 %s -o %t`
- `RUN: %export_asan_opts=symbolize=0:detect_stack_use_after_return=1:handle_abort=1:print_scariness=1:alloc_dealloc_mismatch=1`
- `RUN: ulimit -s 4096`
- `RUN: not %run %t  1 2>&1 | FileCheck %s --check-prefix=CHECK1`
- `RUN: not %run %t  2 2>&1 | FileCheck %s --check-prefix=CHECK2`
- `RUN: not %run %t  3 2>&1 | FileCheck %s --check-prefix=CHECK3`
- `RUN: not %run %t  4 2>&1 | FileCheck %s --check-prefix=CHECK4`
- `RUN: not %run %t  5 2>&1 | FileCheck %s --check-prefix=CHECK5`
- `RUN: not %run %t  6 2>&1 | FileCheck %s --check-prefix=CHECK6`
- `RUN: not %run %t  7 2>&1 | FileCheck %s --check-prefix=CHECK7`
- `RUN: not %run %t  8 2>&1 | FileCheck %s --check-prefix=CHECK8`
- `RUN: not %run %t  9 2>&1 | FileCheck %s --check-prefix=CHECK9`
- `RUN: not %run %t 10 2>&1 | FileCheck %s --check-prefix=CHECK10`
- `RUN: not %run %t 11 2>&1 | FileCheck %s --check-prefix=CHECK11`
- `RUN: not %run %t 12 2>&1 | FileCheck %s --check-prefix=CHECK12`
- `RUN: not %run %t 13 2>&1 | FileCheck %s --check-prefix=CHECK13`
- `RUN: not %run %t 14 2>&1 | FileCheck %s --check-prefix=CHECK14`
- `RUN: not %run %t 15 2>&1 | FileCheck %s --check-prefix=CHECK15`
- Additional directives omitted from this summary: 16.
- FileCheck expectations include: `CHECK1: SCARINESS: 12 (1-byte-read-heap-buffer-overflow)`; `CHECK2: SCARINESS: 17 (4-byte-read-heap-buffer-overflow)`; `CHECK3: SCARINESS: 33 (2-byte-write-heap-buffer-overflow)`; `CHECK4: SCARINESS: 52 (8-byte-write-heap-buffer-overflow-far-from-bounds)`; `CHECK5: SCARINESS: 55 (multi-byte-write-heap-buffer-overflow-far-from-bounds)`; `CHECK6: SCARINESS: 40 (1-byte-read-heap-use-after-free)`; `CHECK7: SCARINESS: 46 (4-byte-write-heap-use-after-free)`; `CHECK8: SCARINESS: 51 (8-byte-read-heap-use-after-free)`; `CHECK9: SCARINESS: 55 (multi-byte-write-heap-use-after-free)`; `CHECK10: SCARINESS: 46 (1-byte-write-stack-buffer-overflow)`; plus 17 more.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
