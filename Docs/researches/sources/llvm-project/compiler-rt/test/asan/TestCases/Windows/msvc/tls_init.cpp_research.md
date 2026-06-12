# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/msvc/tls_init.cpp
## Purpose
This MSVC-specific Windows ASan test validates sanitizer behavior when code is compiled or linked with Microsoft compiler/runtime conventions. It focuses on public sanitizer interface calls; observable calls such as __asan_init, printf.

Source notes/comments that clarify intent:
- Fail the test if we aren't called for the expected reason or we can't write
- stdout.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `my_thread_callback`
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `__asan_init`
- `printf`

## Control Flow
The lit harness has 2 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `windows.h`, `stdio.h`, `string.h`.
- Lit metadata: RUN=2.
- Compile-time symbols/macros observed: `NTAPI`, `PVOID`, `DWORD`, `DLL_PROCESS_ATTACH`, `HANDLE`, `STD_OUTPUT_HANDLE`, `INVALID_HANDLE_VALUE`, `CRT`, `XLC`, `PIMAGE_TLS_CALLBACK`, `_WIN64`, `INCLUDE`.

## Integration Points
- Windows ASan lit substitutions, MSVC/clang-cl compilation modes, and CRT linkage options.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- Public sanitizer interface headers and runtime entry points exposed by compiler-rt.
- Windows SDK APIs for loader, heap, exception, symbol, or thread behavior.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- Windows ABI, loader, heap, and symbolization behavior can vary across architectures and CRT modes, so diagnostics may be sensitive to build flags and OS behavior.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.

## Test/Build Signals
- `RUN: %clang_cl_asan %s -Fe%t.exe /MD`
- `RUN: %run %t.exe | FileCheck %s`
- FileCheck expectations include: `CHECK: my_thread_callback`; `CHECK: ran_before_main: 1`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
