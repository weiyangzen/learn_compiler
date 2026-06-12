# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/symbols_path.cpp
## Purpose
This Windows ASan lit test validates sanitizer behavior against Windows runtime, heap, thread, symbolization, or exception machinery. It focuses on symbolization path behavior; expected diagnostics for heap-buffer-overflow; observable calls such as malloc, free.

Source notes/comments that clarify intent:
- Make sure symbolization works even if the path to the .exe file changes.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `malloc`
- `free`

## Control Flow
The lit harness has 6 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `malloc.h`.
- Lit metadata: RUN=6.
- Compile-time symbols/macros observed: `ADDR`, `WRITE`, `NEXT`, `LINE`.

## Integration Points
- Windows ASan lit substitutions, MSVC/clang-cl compilation modes, and CRT linkage options.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- Windows ABI, loader, heap, and symbolization behavior can vary across architectures and CRT modes, so diagnostics may be sensitive to build flags and OS behavior.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.
- Allocator quarantine, redzone size, and interception options affect whether the expected access lands in poisoned shadow memory.

## Test/Build Signals
- `RUN: mkdir %t || true`
- `RUN: %clang_cl_asan %Od %s %Fe%t/symbols_path.exe`
- `RUN: not %run %t/symbols_path.exe 2>&1 | FileCheck %s`
- `RUN: mkdir %t2 || true`
- `RUN: mv %t/* %t2`
- `RUN: not %run %t2/symbols_path.exe 2>&1 | FileCheck %s`
- FileCheck expectations include: `CHECK: AddressSanitizer: heap-buffer-overflow on address [[ADDR:0x[0-9a-f]+]]`; `CHECK: WRITE of size 1 at [[ADDR]] thread T0`; `CHECK-NEXT: {{#0 .* main .*symbols_path.cpp}}:[[@LINE-3]]`; `CHECK: [[ADDR]] is located 1 bytes before 42-byte region`; `CHECK: allocated by thread T0 here:`; `CHECK-NEXT: {{#0 .* malloc}}`; `CHECK: {{ #[1-3] .* main .*symbols_path.cpp}}:[[@LINE-8]]`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
