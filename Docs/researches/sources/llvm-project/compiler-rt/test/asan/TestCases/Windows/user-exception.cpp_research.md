# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/user-exception.cpp
## Purpose
This Windows ASan lit test validates sanitizer behavior against Windows runtime, heap, thread, symbolization, or exception machinery. It focuses on exception propagation around sanitizer instrumentation; expected diagnostics for access-violation; observable calls such as fprintf.

Source notes/comments that clarify intent:
- Test the default.
- This test exits zero when its unhandled exception filter is set. ASan should
- not disturb it when handle_segv=0.
- USER: in main

## Important APIs/Data Structures
Key local definitions observed in the source:
- `SEHHandler`
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `fprintf`

## Control Flow
The lit harness has 4 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result.

## Dependencies
- Headers: `windows.h`, `stdio.h`.
- Lit metadata: RUN=4.
- Compile-time symbols/macros observed: `ASAN_OPTIONS`, `USER`, `ASAN`, `ERROR`, `WINAPI`, `EXCEPTION_POINTERS`, `DWORD`, `EXCEPTION_ACCESS_VIOLATION`, `EXCEPTION_CONTINUE_SEARCH`.

## Integration Points
- Windows ASan lit substitutions, MSVC/clang-cl compilation modes, and CRT linkage options.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- Windows SDK APIs for loader, heap, exception, symbol, or thread behavior.

## Risks
- Windows ABI, loader, heap, and symbolization behavior can vary across architectures and CRT modes, so diagnostics may be sensitive to build flags and OS behavior.
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.

## Test/Build Signals
- `RUN: %clang_cl_asan %Od %s %Fe%t`
- `RUN: env ASAN_OPTIONS=handle_segv=0 %run %t 2>&1 | FileCheck %s --check-prefix=USER`
- `RUN: env ASAN_OPTIONS=handle_segv=1 not %run %t 2>&1 | FileCheck %s --check-prefix=ASAN`
- `RUN: not %run %t 2>&1 | FileCheck %s --check-prefix=ASAN`

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
