# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/rtlallocateheap_realloc_in_place.cpp
## Purpose
This Windows ASan lit test validates sanitizer behavior against Windows runtime, heap, thread, symbolization, or exception machinery. It focuses on dynamic stack allocation redzones and unpoisoning; NT heap allocator interception; reallocation semantics and stale pointer diagnostics; expected diagnostics for heap-buffer-overflow; observable calls such as GetModuleHandle, GetProcAddress, RtlAllocateHeap_ptr, GetProcessHeap, RtlReAllocateHeap_ptr.

Source notes/comments that clarify intent:
- TODO: Growing is currently not supported
- TODO: Shrinking is currently not supported
- TODO: Writing behind the shrinked part is currently not detected.
- Therefore test writing behind the original allocation for now.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `GetModuleHandle`
- `GetProcAddress`
- `RtlAllocateHeap_ptr`
- `GetProcessHeap`
- `RtlReAllocateHeap_ptr`
- `RtlFreeHeap_ptr`

## Control Flow
The lit harness has 2 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Dynamic loading paths resolve exported symbols or unload DLLs to exercise runtime registration and teardown paths. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `stdio.h`, `windows.h`.
- Lit metadata: RUN=2.
- Compile-time symbols/macros observed: `PVOID`, `ULONG`, `SIZE_T`, `HMODULE`, `TODO`, `HEAP_REALLOC_IN_PLACE_ONLY`, `ADDR`, `WRITE`.

## Integration Points
- Windows ASan lit substitutions, MSVC/clang-cl compilation modes, and CRT linkage options.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- Windows SDK APIs for loader, heap, exception, symbol, or thread behavior.

## Risks
- Windows ABI, loader, heap, and symbolization behavior can vary across architectures and CRT modes, so diagnostics may be sensitive to build flags and OS behavior.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.
- Allocator quarantine, redzone size, and interception options affect whether the expected access lands in poisoned shadow memory.

## Test/Build Signals
- `RUN: %clang_cl_asan %Od %s %Fe%t %MD`
- `RUN: %env_asan_opts=windows_hook_rtl_allocators=true not %run %t 2>&1 | FileCheck %s`
- FileCheck expectations include: `CHECK: Okay alloc`; `CHECK: Okay grow failed`; `CHECK: Okay shrinking return the original pointer`; `CHECK: Okay 7`; `CHECK: AddressSanitizer: heap-buffer-overflow on address [[ADDR:0x[0-9a-f]+]]`; `CHECK: WRITE of size 1 at [[ADDR]] thread T0`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
