# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/thread_suspended.cpp
## Purpose
This Windows ASan lit test validates sanitizer behavior against Windows runtime, heap, thread, symbolization, or exception machinery. It focuses on thread creation, stack handling, and ASan thread teardown paths; observable calls such as CreateThread, ResumeThread, WaitForSingleObject, GetExitCodeThread, CloseHandle.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `thread_proc`
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `CreateThread`
- `ResumeThread`
- `WaitForSingleObject`
- `GetExitCodeThread`
- `CloseHandle`

## Control Flow
The lit harness has 2 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Worker entry points execute on secondary threads, then the primary thread waits for completion before observing ASan reports or exit status.

## Dependencies
- Headers: `windows.h`.
- Lit metadata: RUN=2.
- Compile-time symbols/macros observed: `DWORD`, `WINAPI`, `HANDLE`, `CREATE_SUSPENDED`, `WAIT_OBJECT_0`, `INFINITE`.

## Integration Points
- Windows ASan lit substitutions, MSVC/clang-cl compilation modes, and CRT linkage options.
- Windows SDK APIs for loader, heap, exception, symbol, or thread behavior.

## Risks
- Windows ABI, loader, heap, and symbolization behavior can vary across architectures and CRT modes, so diagnostics may be sensitive to build flags and OS behavior.
- Thread timing and stack reuse make this sensitive to scheduling, teardown, and sanitizer thread bookkeeping.

## Test/Build Signals
- `RUN: %clang_cl_asan %Od %s %Fe%t`
- `RUN: %run %t`

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
