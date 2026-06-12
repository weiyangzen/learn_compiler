# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/recalloc_sanity.cpp
## Purpose
This Windows ASan lit test validates sanitizer behavior against Windows runtime, heap, thread, symbolization, or exception machinery. It focuses on observable calls such as calloc, assert, _recalloc, fprintf.

Source notes/comments that clarify intent:
- Workaround for "LINK : fatal error LNK1318: Unexpected PDB error"

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `calloc`
- `assert`
- `_recalloc`
- `fprintf`

## Control Flow
The lit harness has 4 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `cassert`, `stdio.h`, `windows.h`.
- Lit metadata: RUN=4.
- Compile-time symbols/macros observed: `LINK`, `LNK1318`, `PDB`, `BYTE`, `NOT`.

## Integration Points
- Windows ASan lit substitutions, MSVC/clang-cl compilation modes, and CRT linkage options.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- Windows SDK APIs for loader, heap, exception, symbol, or thread behavior.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- Windows ABI, loader, heap, and symbolization behavior can vary across architectures and CRT modes, so diagnostics may be sensitive to build flags and OS behavior.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- Allocator quarantine, redzone size, and interception options affect whether the expected access lands in poisoned shadow memory.

## Test/Build Signals
- `RUN: rm -f %t.pdb`
- `RUN: %clang_cl_asan %s -o %t.exe`
- `RUN: %run %t.exe 2>&1 | FileCheck %s`
- `RUN: %clang_cl %s -o %t.exe`
- FileCheck expectations include: `CHECK-NOT: Assertion`; `CHECK: passed`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
