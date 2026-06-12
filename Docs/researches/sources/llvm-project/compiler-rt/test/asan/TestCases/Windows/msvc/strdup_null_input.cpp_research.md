# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/msvc/strdup_null_input.cpp
## Purpose
This MSVC-specific Windows ASan test validates sanitizer behavior when code is compiled or linked with Microsoft compiler/runtime conventions. It focuses on libc string interceptor behavior and strict string checks; observable calls such as free, puts.

Source notes/comments that clarify intent:
- Null input is valid to strdup on Windows.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `free`
- `puts`

## Control Flow
The lit harness has 2 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `malloc.h`, `stdio.h`, `string.h`.
- Lit metadata: RUN=2.

## Integration Points
- Windows ASan lit substitutions, MSVC/clang-cl compilation modes, and CRT linkage options.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- Windows ABI, loader, heap, and symbolization behavior can vary across architectures and CRT modes, so diagnostics may be sensitive to build flags and OS behavior.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- Allocator quarantine, redzone size, and interception options affect whether the expected access lands in poisoned shadow memory.

## Test/Build Signals
- `RUN: %clang_cl_asan %s -Fe%t.exe`
- `RUN: %run %t.exe | FileCheck %s`
- FileCheck expectations include: `CHECK: Success`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
