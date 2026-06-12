# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/debug_stacks.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on ASan debug helper interfaces and report inspection; public sanitizer interface calls; expected diagnostics for heap-use-after-free; observable calls such as malloc, free, __asan_get_alloc_stack, fprintf, __asan_get_free_stack.

Source notes/comments that clarify intent:
- Check that the stack trace debugging API works and returns correct
- malloc and free stacks.
- FIXME: Figure out why allocation/free stack traces may be too short on ARM.
- Disable stderr buffering. Needed on Windows.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `func1`
- `func2`
- `main`
- `fprintf`
Runtime, libc, platform, or sanitizer APIs used:
- `malloc`
- `free`
- `__asan_get_alloc_stack`
- `fprintf`
- `__asan_get_free_stack`

## Control Flow
The lit harness has 1 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `sanitizer/asan_interface.h`, `stdio.h`, `stdlib.h`.
- Lit metadata: RUN=1, REQUIRES=1.
- Compile-time symbols/macros observed: `API`, `MSVC`, `FIXME`, `ARM`, `_WIN64`, `PTR`, `_IONBF`, `ALLOC_FRAME_0`, `ALLOC_FRAME_1`, `FREE_FRAME_0`, `FREE_FRAME_1`, `BOOM`, `ERROR`, `WRITE`.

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
- `RUN: %clangxx_asan -O0 %if MSVC %{ /wd4477 %} %s -o %t && not %run %t 2>&1 | FileCheck %s`
- `REQUIRES: stable-runtime`
- FileCheck expectations include: `CHECK: alloc stack retval ok`; `CHECK: thread id = 0`; `CHECK: 0x{{0*}}[[ALLOC_FRAME_0:[0-9a-f]+]]`; `CHECK: 0x{{0*}}[[ALLOC_FRAME_1:[0-9a-f]+]]`; `CHECK: free stack retval ok`; `CHECK: 0x{{0*}}[[FREE_FRAME_0:[0-9a-f]+]]`; `CHECK: 0x{{0*}}[[FREE_FRAME_1:[0-9a-f]+]]`; `CHECK: ERROR: AddressSanitizer: heap-use-after-free`; `CHECK: WRITE of size 1 at 0x{{.*}}`; `CHECK: freed by thread T0 here:`; plus 5 more.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
