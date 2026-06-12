# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/msvc/dll_seh.cpp
## Purpose
This MSVC-specific Windows ASan test validates sanitizer behavior when code is compiled or linked with Microsoft compiler/runtime conventions. It focuses on structured exception handling and stack poisoning interactions; public sanitizer interface calls; observable calls such as __asan_address_is_poisoned, fprintf, assert.

Source notes/comments that clarify intent:
- Check both -GS and -GS- builds:
- Should just "#include <sanitizer/asan_interface.h>" when C++ exceptions are
- supported and we don't need to use CL.
- FIXME: Invert this assertion once we fix

## Important APIs/Data Structures
Key local definitions observed in the source:
- `__declspec`
- `Throw`
- `ThrowAndCatch`
- `test_function`
Runtime, libc, platform, or sanitizer APIs used:
- `__asan_address_is_poisoned`
- `fprintf`
- `assert`

## Control Flow
The lit harness has 4 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Structured exception blocks route the fault through Windows SEH before the test rechecks ASan poisoning state.

## Dependencies
- Headers: `windows.h`, `assert.h`, `stdio.h`.
- Lit metadata: RUN=4.
- Compile-time symbols/macros observed: `EXCEPTION_EXECUTE_HANDLER`, `FIXME`.

## Integration Points
- Windows ASan lit substitutions, MSVC/clang-cl compilation modes, and CRT linkage options.
- Public sanitizer interface headers and runtime entry points exposed by compiler-rt.
- Windows SDK APIs for loader, heap, exception, symbol, or thread behavior.

## Risks
- Windows ABI, loader, heap, and symbolization behavior can vary across architectures and CRT modes, so diagnostics may be sensitive to build flags and OS behavior.

## Test/Build Signals
- `RUN: %clang_cl_asan -Od %p/../dll_host.cpp -Fe%t`
- `RUN: %clang_cl_asan -GS  -LD -Od %s -Fe%t.dll`
- `RUN: %run %t %t.dll`
- `RUN: %clang_cl_asan -GS- -LD -Od %s -Fe%t.dll`

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
