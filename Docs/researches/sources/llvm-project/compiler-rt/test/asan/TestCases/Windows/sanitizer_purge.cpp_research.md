# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/sanitizer_purge.cpp
## Purpose
This Windows ASan lit test validates sanitizer behavior against Windows runtime, heap, thread, symbolization, or exception machinery. It focuses on public sanitizer interface calls; observable calls such as malloc, free, __sanitizer_purge_allocator.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `GetRSS`
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `malloc`
- `free`
- `__sanitizer_purge_allocator`

## Control Flow
The lit harness has 2 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result.

## Dependencies
- Headers: `Windows.h`, `stdio.h`, `sanitizer/allocator_interface.h`, `psapi.h`.
- Lit metadata: RUN=2, REQUIRES=1.
- Compile-time symbols/macros observed: `PROCESS_MEMORY_COUNTERS`.

## Integration Points
- Windows ASan lit substitutions, MSVC/clang-cl compilation modes, and CRT linkage options.
- Public sanitizer interface headers and runtime entry points exposed by compiler-rt.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- Windows ABI, loader, heap, and symbolization behavior can vary across architectures and CRT modes, so diagnostics may be sensitive to build flags and OS behavior.
- Allocator quarantine, redzone size, and interception options affect whether the expected access lands in poisoned shadow memory.

## Test/Build Signals
- `RUN: %clang_cl_asan %Od %s %Fe%t`
- `RUN: %t`
- `REQUIRES: asan-64-bits`

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
