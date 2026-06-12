# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/operator_array_new_uaf.cpp
## Purpose
This Windows ASan lit test validates sanitizer behavior against Windows runtime, heap, thread, symbolization, or exception machinery. It focuses on C++ array new[] allocation diagnostics; expected diagnostics for heap-use-after-free.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`

## Control Flow
The lit harness has 2 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `windows.h`.
- Lit metadata: RUN=2.
- Compile-time symbols/macros observed: `ADDR`, `WRITE`, `LINE`, `LABEL`.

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
- `RUN: %clang_cl_asan %Od %s %Fe%t`
- `RUN: not %run %t 2>&1 | FileCheck %s`
- FileCheck expectations include: `CHECK: AddressSanitizer: heap-use-after-free on address [[ADDR:0x[0-9a-f]+]]`; `CHECK: WRITE of size 1 at [[ADDR]] thread T0`; `CHECK: {{#0 .* main .*operator_array_new_uaf.cpp}}:[[@LINE-3]]`; `CHECK: [[ADDR]] is located 0 bytes inside of 42-byte region`; `CHECK-LABEL: freed by thread T0 here:`; `CHECK: {{#0 .* operator delete}}[]`; `CHECK: {{#1 .* main .*operator_array_new_uaf.cpp}}:[[@LINE-8]]`; `CHECK-LABEL: previously allocated by thread T0 here:`; `CHECK: {{#0 .* operator new}}[]`; `CHECK: {{#1 .* main .*operator_array_new_uaf.cpp}}:[[@LINE-12]]`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
