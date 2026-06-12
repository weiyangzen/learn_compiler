# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/report_globals_vs_freelibrary.cpp
## Purpose
This Windows ASan lit test validates sanitizer behavior against Windows runtime, heap, thread, symbolization, or exception machinery. It focuses on global variable poisoning, symbolization, and initialization diagnostics; observable calls such as printf, LoadLibrary, FreeLibrary.

Source notes/comments that clarify intent:
- On DLL load, the "in DLL\n" string is registered:

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
- `DllMain`
Runtime, libc, platform, or sanitizer APIs used:
- `printf`
- `LoadLibrary`
- `FreeLibrary`

## Control Flow
The lit harness has 3 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Dynamic loading paths resolve exported symbols or unload DLLs to exercise runtime registration and teardown paths. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `windows.h`, `stdio.h`, `string.h`.
- Lit metadata: RUN=3.
- Compile-time symbols/macros observed: `DDLL`, `DEXE`, `EXE`, `DLL`, `HMODULE`, `NEXT`, `BOOL`, `WINAPI`, `DWORD`, `LPVOID`.

## Integration Points
- Windows ASan lit substitutions, MSVC/clang-cl compilation modes, and CRT linkage options.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- Windows SDK APIs for loader, heap, exception, symbol, or thread behavior.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- Windows ABI, loader, heap, and symbolization behavior can vary across architectures and CRT modes, so diagnostics may be sensitive to build flags and OS behavior.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.

## Test/Build Signals
- `RUN: %clang_cl_asan %LD %Od -DDLL %s %Fe%t.dll`
- `RUN: %clang_cl_asan %Od -DEXE %s %Fe%te.exe`
- `RUN: %env_asan_opts=report_globals=2 %run %te.exe %t.dll 2>&1 | FileCheck %s`
- FileCheck expectations include: `CHECK: time to load DLL`; `CHECK: Added Global{{.*}} size=19`; `CHECK: in DLL(reason=1)`; `CHECK: in DLL(reason=0)`; `CHECK-NEXT: Removed Global{{.*}} size=19`; `CHECK: bye!`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
