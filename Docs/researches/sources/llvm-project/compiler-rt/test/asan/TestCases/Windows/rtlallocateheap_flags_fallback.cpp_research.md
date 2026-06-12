# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/rtlallocateheap_flags_fallback.cpp
## Purpose
This Windows ASan lit test validates sanitizer behavior against Windows runtime, heap, thread, symbolization, or exception machinery. It focuses on dynamic stack allocation redzones and unpoisoning; NT heap allocator interception; public sanitizer interface calls; observable calls such as __sanitizer_get_ownership, GetModuleHandle, puts, GetProcAddress, RtlAllocateHeap_ptr.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `__sanitizer_get_ownership`
- `GetModuleHandle`
- `puts`
- `GetProcAddress`
- `RtlAllocateHeap_ptr`
- `GetProcessHeap`
- `assert`
- `RtlFreeHeap_ptr`

## Control Flow
The lit harness has 2 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Dynamic loading paths resolve exported symbols or unload DLLs to exercise runtime registration and teardown paths. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `assert.h`, `stdio.h`, `windows.h`.
- Lit metadata: RUN=2, UNSUPPORTED=1.
- Compile-time symbols/macros observed: `PVOID`, `ULONG`, `SIZE_T`, `HMODULE`, `HEAP_GENERATE_EXCEPTIONS`.

## Integration Points
- Windows ASan lit substitutions, MSVC/clang-cl compilation modes, and CRT linkage options.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- Public sanitizer interface headers and runtime entry points exposed by compiler-rt.
- Windows SDK APIs for loader, heap, exception, symbol, or thread behavior.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- Windows ABI, loader, heap, and symbolization behavior can vary across architectures and CRT modes, so diagnostics may be sensitive to build flags and OS behavior.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- Allocator quarantine, redzone size, and interception options affect whether the expected access lands in poisoned shadow memory.

## Test/Build Signals
- `RUN: %clang_cl_asan %Od %s %Fe%t %MD`
- `RUN: %env_asan_opts=windows_hook_rtl_allocators=true %run %t 2>&1 | FileCheck %s`
- `UNSUPPORTED: asan-64-bits`
- FileCheck expectations include: `CHECK: Okay`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
