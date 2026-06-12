# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/rtlallocateheap_dll_unload_double_free.cpp
## Purpose
This Windows ASan lit test validates sanitizer behavior against Windows runtime, heap, thread, symbolization, or exception machinery. It focuses on dynamic stack allocation redzones and unpoisoning; NT heap allocator interception; observable calls such as GetModuleHandle, puts, GetProcAddress, RtlAllocateHeap_ptr, GetProcessHeap.

Source notes/comments that clarify intent:
- Because this pointer was allocated pre-hooking,
- this will dump as a nested bug. Asan attempts to free
- the pointer and AV's, so the ASAN exception handler
- will dump as a 'nested bug'.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
- `DllMain`
Runtime, libc, platform, or sanitizer APIs used:
- `GetModuleHandle`
- `puts`
- `GetProcAddress`
- `RtlAllocateHeap_ptr`
- `GetProcessHeap`
- `assert`
- `FreeLibrary`
- `RtlFreeHeap_ptr`
- `fprintf`

## Control Flow
The lit harness has 3 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Dynamic loading paths resolve exported symbols or unload DLLs to exercise runtime registration and teardown paths. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `cassert`, `stdio.h`, `windows.h`.
- Lit metadata: RUN=3, REQUIRES=2.
- Compile-time symbols/macros observed: `DDLL`, `DEXE`, `EXE`, `PVOID`, `ULONG`, `SIZE_T`, `HMODULE`, `INVALID_HANDLE_VALUE`, `ASAN`, `DLL`, `BOOL`, `WINAPI`, `DWORD`, `LPVOID`.

## Integration Points
- Windows ASan lit substitutions, MSVC/clang-cl compilation modes, and CRT linkage options.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- Windows SDK APIs for loader, heap, exception, symbol, or thread behavior.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- Windows ABI, loader, heap, and symbolization behavior can vary across architectures and CRT modes, so diagnostics may be sensitive to build flags and OS behavior.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- Allocator quarantine, redzone size, and interception options affect whether the expected access lands in poisoned shadow memory.

## Test/Build Signals
- `RUN: %clang_cl_asan %LD %Od -DDLL %s %Fe%t.dll`
- `RUN: %clang_cl %Od -DEXE %s %Fe%te.exe`
- `RUN: %env_asan_opts=windows_hook_rtl_allocators=true not %run %te.exe %t.dll 2>&1 | FileCheck %s`
- `REQUIRES: asan-dynamic-runtime`
- `REQUIRES: asan-32-bits`
- FileCheck expectations include: `CHECK: in DLL(reason=1)`; `CHECK: in DLL(reason=0)`; `CHECK: AddressSanitizer: nested bug in the same thread, aborting.`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
