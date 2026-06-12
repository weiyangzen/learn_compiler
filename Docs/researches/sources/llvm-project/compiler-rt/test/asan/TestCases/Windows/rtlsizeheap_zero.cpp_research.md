# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/rtlsizeheap_zero.cpp
## Purpose
This Windows ASan lit test validates sanitizer behavior against Windows runtime, heap, thread, symbolization, or exception machinery. It focuses on NT heap sizing interception; expected diagnostics for heap-buffer-overflow; observable calls such as GetModuleHandle, puts, GetProcAddress, RtlAllocateHeap_ptr, GetProcessHeap.

Source notes/comments that clarify intent:
- Verify that zero-size heap allocations report size 0 through Windows heap
- size APIs, preventing false positives when the result is used with memset.
- Test RtlAllocateHeap with zero size
- heap-buffer-overflow since actual size is 0

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `GetModuleHandle`
- `puts`
- `GetProcAddress`
- `RtlAllocateHeap_ptr`
- `GetProcessHeap`
- `RtlSizeHeap_ptr`
- `memset`
- `RtlFreeHeap_ptr`
- `malloc`
- `free`

## Control Flow
The lit harness has 4 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Dynamic loading paths resolve exported symbols or unload DLLs to exercise runtime registration and teardown paths. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `malloc.h`, `stdio.h`, `windows.h`.
- Lit metadata: RUN=4.
- Compile-time symbols/macros observed: `DFAIL_CHECK`, `FAIL`, `PVOID`, `ULONG`, `SIZE_T`, `BOOL`, `HMODULE`, `HEAP_ZERO_MEMORY`, `FAIL_CHECK`, `HGLOBAL`, `GMEM_FIXED`, `GMEM_ZEROINIT`, `HLOCAL`, `LMEM_FIXED`, `LMEM_ZEROINIT`, `NOT`.

## Integration Points
- Windows ASan lit substitutions, MSVC/clang-cl compilation modes, and CRT linkage options.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- Windows SDK APIs for loader, heap, exception, symbol, or thread behavior.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- Windows ABI, loader, heap, and symbolization behavior can vary across architectures and CRT modes, so diagnostics may be sensitive to build flags and OS behavior.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.
- Allocator quarantine, redzone size, and interception options affect whether the expected access lands in poisoned shadow memory.

## Test/Build Signals
- `RUN: %clang_cl_asan %s %Fe%t`
- `RUN: %env_asan_opts=windows_hook_rtl_allocators=true %run %t 2>&1 | FileCheck %s`
- `RUN: %clang_cl_asan %s %Fe%t -DFAIL_CHECK`
- `RUN: %env_asan_opts=windows_hook_rtl_allocators=true not %run %t 2>&1 | FileCheck %s --check-prefix=CHECK-FAIL`
- FileCheck expectations include: `CHECK: Success`; `CHECK-NOT: AddressSanitizer: heap-buffer-overflow`; `CHECK-FAIL: AddressSanitizer: heap-buffer-overflow`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
