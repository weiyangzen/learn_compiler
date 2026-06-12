# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/exitcode.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on observable calls such as printf, GetLastError, exit, memset, WaitForSingleObject.

Source notes/comments that clarify intent:
- Android doesn't have spawn.h or posix_spawn.
- Set an environment variable to tell the child process to interrupt
- itself.
- Wait until the child exits.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `spawn_child`
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `printf`
- `GetLastError`
- `exit`
- `memset`
- `WaitForSingleObject`
- `CloseHandle`

## Control Flow
The lit harness has 2 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `stdlib.h`, `stdio.h`, `windows.h`, `spawn.h`, `errno.h`, `sys/wait.h`, `TargetConditionals.h`, `crt_externs.h`.
- Lit metadata: RUN=2, UNSUPPORTED=1.
- Compile-time symbols/macros observed: `MSVC`, `_WIN32`, `CRASH_FOR_TEST`, `STARTUPINFOW`, `PROCESS_INFORMATION`, `INFINITE`, `DWORD`, `__APPLE__`, `TARGET_OS_IPHONE`, `USE_NSGETENVIRON`, `EINTR`, `WIFEXITED`, `WEXITSTATUS`, `ASAN_OPTIONS`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- Windows SDK APIs for loader, heap, exception, symbol, or thread behavior.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- Allocator quarantine, redzone size, and interception options affect whether the expected access lands in poisoned shadow memory.

## Test/Build Signals
- `RUN: %clangxx_asan -g %if !MSVC %{ -Wno-deprecated-declarations %} %s -o %t`
- `RUN: %env_asan_opts=exitcode=42 %run %t | FileCheck %s`
- `UNSUPPORTED: android`
- FileCheck expectations include: `CHECK: got expected 42 exit code`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
