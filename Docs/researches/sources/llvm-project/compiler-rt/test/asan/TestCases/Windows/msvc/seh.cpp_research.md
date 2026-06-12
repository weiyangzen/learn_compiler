# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/msvc/seh.cpp
## Purpose
This MSVC-specific Windows ASan test validates sanitizer behavior when code is compiled or linked with Microsoft compiler/runtime conventions. It focuses on structured exception handling and stack poisoning interactions; public sanitizer interface calls; observable calls such as __asan_address_is_poisoned, fprintf, assert.

Source notes/comments that clarify intent:
- Make sure that ASan works with SEH in both Clang and MSVC. MSVC uses a
- different EH personality depending on the -GS setting, so test both -GS+ and
- -GS-.
- Should just "#include <sanitizer/asan_interface.h>" when C++ exceptions are

## Important APIs/Data Structures
Key local definitions observed in the source:
- `__declspec`
- `Throw`
- `ThrowAndCatch`
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `__asan_address_is_poisoned`
- `fprintf`
- `assert`

## Control Flow
The lit harness has 5 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Structured exception blocks route the fault through Windows SEH before the test rechecks ASan poisoning state.

## Dependencies
- Headers: `windows.h`, `assert.h`, `stdio.h`.
- Lit metadata: RUN=5.
- Compile-time symbols/macros observed: `SEH`, `MSVC`, `DCOMPILE_SEH`, `DCOMPILE_MAIN`, `COMPILE_SEH`, `EXCEPTION_EXECUTE_HANDLER`, `COMPILE_MAIN`, `FIXME`.

## Integration Points
- Windows ASan lit substitutions, MSVC/clang-cl compilation modes, and CRT linkage options.
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- Public sanitizer interface headers and runtime entry points exposed by compiler-rt.
- Windows SDK APIs for loader, heap, exception, symbol, or thread behavior.

## Risks
- Windows ABI, loader, heap, and symbolization behavior can vary across architectures and CRT modes, so diagnostics may be sensitive to build flags and OS behavior.

## Test/Build Signals
- `RUN: cl /EHa %MD -c %s -Fo%t.obj -DCOMPILE_SEH`
- `RUN: %clangxx_asan -o %t.exe %s %t.obj -DCOMPILE_MAIN`
- `RUN: %run %t.exe`
- `RUN: cl /EHa %MD -GS- -c %s -Fo%t.obj -DCOMPILE_SEH`
- `RUN: %clang_cl_asan /EHa %MD %s -DCOMPILE_SEH -Fe%t.exe -DCOMPILE_MAIN`

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
