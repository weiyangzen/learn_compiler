# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/msvc/use_after_return_linkage.cpp
## Purpose
This MSVC-specific Windows ASan test validates sanitizer behavior when code is compiled or linked with Microsoft compiler/runtime conventions. It focuses on use-after-free or use-after-return reporting.

Source notes/comments that clarify intent:
- Make sure LIBCMT doesn't accidentally get added to the list of DEFAULTLIB
- directives.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `foo`
- `__declspec`

## Control Flow
The lit harness has 1 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Lit metadata: RUN=1, REQUIRES=1.
- Compile-time symbols/macros observed: `LIBCMT`, `DEFAULTLIB`, `NOT`.

## Integration Points
- Windows ASan lit substitutions, MSVC/clang-cl compilation modes, and CRT linkage options.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- Windows ABI, loader, heap, and symbolization behavior can vary across architectures and CRT modes, so diagnostics may be sensitive to build flags and OS behavior.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.

## Test/Build Signals
- `REQUIRES: asan-dynamic-runtime`
- `RUN: %clang_cl_asan -LD %s | FileCheck %s`
- FileCheck expectations include: `CHECK: Creating library`; `CHECK-NOT: LIBCMT`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
