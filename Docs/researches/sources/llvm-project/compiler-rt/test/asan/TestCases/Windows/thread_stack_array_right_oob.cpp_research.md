# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/thread_stack_array_right_oob.cpp
## Purpose
This Windows ASan lit test validates sanitizer behavior against Windows runtime, heap, thread, symbolization, or exception machinery. It focuses on thread creation, stack handling, and ASan thread teardown paths; stack array redzone instrumentation; expected diagnostics for stack-buffer-overflow; observable calls such as CreateThread, WaitForSingleObject.

Source notes/comments that clarify intent:
- A failure to create a thread should fail the test!

## Important APIs/Data Structures
Key local definitions observed in the source:
- `thread_proc`
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `CreateThread`
- `WaitForSingleObject`

## Control Flow
The lit harness has 2 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Worker entry points execute on secondary threads, then the primary thread waits for completion before observing ASan reports or exit status. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `windows.h`.
- Lit metadata: RUN=2.
- Compile-time symbols/macros observed: `DWORD`, `WINAPI`, `ADDR`, `WRITE`, `LINE`, `HANDLE`, `INFINITE`.

## Integration Points
- Windows ASan lit substitutions, MSVC/clang-cl compilation modes, and CRT linkage options.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- Windows SDK APIs for loader, heap, exception, symbol, or thread behavior.

## Risks
- Windows ABI, loader, heap, and symbolization behavior can vary across architectures and CRT modes, so diagnostics may be sensitive to build flags and OS behavior.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.
- Thread timing and stack reuse make this sensitive to scheduling, teardown, and sanitizer thread bookkeeping.

## Test/Build Signals
- `RUN: %clang_cl_asan %Od %s %Fe%t`
- `RUN: not %run %t 2>&1 | FileCheck %s`
- FileCheck expectations include: `CHECK: AddressSanitizer: stack-buffer-overflow on address [[ADDR:0x[0-9a-f]+]]`; `CHECK: WRITE of size 1 at [[ADDR]] thread T1`; `CHECK: {{#0 .* thread_proc.*thread_stack_array_right_oob.cpp}}:[[@LINE-3]]`; `CHECK: Address [[ADDR]] is located in stack of thread T1 at offset {{.*}} in frame`; `CHECK: thread_proc`; `CHECK: Thread T1 created by T0 here:`; `CHECK: {{#[01] .* main .*thread_stack_array_right_oob.cpp}}:[[@LINE-2]]`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
