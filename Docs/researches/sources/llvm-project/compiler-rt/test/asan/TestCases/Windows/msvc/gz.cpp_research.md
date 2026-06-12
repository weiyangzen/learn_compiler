# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/msvc/gz.cpp
## Purpose
This MSVC-specific Windows ASan test validates sanitizer behavior when code is compiled or linked with Microsoft compiler/runtime conventions. It focuses on public sanitizer interface calls; observable calls such as __asan_poison_memory_region.

Source notes/comments that clarify intent:
- Make sure that ASan works with non-cdecl default calling conventions.
- Many x86 projects pass `/Gz` to their compiles, so that __stdcall is the default,
- but LLVM is built with __cdecl.
- includes a declaration of `_ReturnAddress`

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `__asan_poison_memory_region`

## Control Flow
The lit harness has 1 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result.

## Dependencies
- Headers: `intrin.h`, `sanitizer/asan_interface.h`.
- Lit metadata: RUN=1.
- Compile-time symbols/macros observed: `LLVM`.

## Integration Points
- Windows ASan lit substitutions, MSVC/clang-cl compilation modes, and CRT linkage options.
- Public sanitizer interface headers and runtime entry points exposed by compiler-rt.

## Risks
- Windows ABI, loader, heap, and symbolization behavior can vary across architectures and CRT modes, so diagnostics may be sensitive to build flags and OS behavior.

## Test/Build Signals
- `RUN: %clang_cl_asan -Gz %Od %s %Fe%t`

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
