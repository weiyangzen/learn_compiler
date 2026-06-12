# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/rtlallocateheap_zero.cpp
## Purpose
This Windows ASan lit test validates sanitizer behavior against Windows runtime, heap, thread, symbolization, or exception machinery. It focuses on dynamic stack allocation redzones and unpoisoning; NT heap allocator interception; expected diagnostics for heap-buffer-overflow; observable calls such as GetModuleHandle, puts, GetProcAddress, RtlAllocateHeap_ptr, GetProcessHeap.

Source notes/comments that clarify intent:
- Check that the buffer is zeroed.
- Zero the newly allocated memory.
- Check that the first part of the buffer still has the old contents.
- Check that the new part of the buffer is zeroed.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `GetModuleHandle`
- `puts`
- `GetProcAddress`
- `RtlAllocateHeap_ptr`
- `GetProcessHeap`
- `assert`
- `memset`
- `RtlReAllocateHeap_ptr`

## Control Flow
The lit harness has 2 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Dynamic loading paths resolve exported symbols or unload DLLs to exercise runtime registration and teardown paths. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `assert.h`, `stdio.h`, `windows.h`.
- Lit metadata: RUN=2, UNSUPPORTED=1.
- Compile-time symbols/macros observed: `PVOID`, `ULONG`, `SIZE_T`, `HMODULE`, `HEAP_ZERO_MEMORY`, `ADDR`, `WRITE`.

## Integration Points
- Windows ASan lit substitutions, MSVC/clang-cl compilation modes, and CRT linkage options.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- Windows SDK APIs for loader, heap, exception, symbol, or thread behavior.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- Windows ABI, loader, heap, and symbolization behavior can vary across architectures and CRT modes, so diagnostics may be sensitive to build flags and OS behavior.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.
- Allocator quarantine, redzone size, and interception options affect whether the expected access lands in poisoned shadow memory.

## Test/Build Signals
- `RUN: %clang_cl_asan %Od %s %Fe%t %MD`
- `RUN: %env_asan_opts=windows_hook_rtl_allocators=true not %run %t 2>&1 | FileCheck %s`
- `UNSUPPORTED: asan-64-bits`
- FileCheck expectations include: `CHECK: AddressSanitizer: heap-buffer-overflow on address [[ADDR:0x[0-9a-f]+]]`; `CHECK: WRITE of size 1 at [[ADDR]] thread T0`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
