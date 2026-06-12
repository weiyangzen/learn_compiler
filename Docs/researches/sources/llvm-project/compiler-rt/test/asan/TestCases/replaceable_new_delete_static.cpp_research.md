# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/replaceable_new_delete_static.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on observable calls such as fprintf, malloc, free.

Source notes/comments that clarify intent:
- Ensure that operator new/delete are still replaceable using static-libsan.
- FIXME: Weak symbols aren't supported on Windows, although some code in
- compiler-rt already exists to solve this problem. We should probably define
- the new/delete interceptors as "weak" using those workarounds as well.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `fprintf`
- `malloc`
- `free`

## Control Flow
The lit harness has 1 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `cstdio`, `cstdlib`, `new`.
- Lit metadata: RUN=1, REQUIRES=1, UNSUPPORTED=1.
- Compile-time symbols/macros observed: `FIXME`, `ERROR`.

## Integration Points
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- Allocator quarantine, redzone size, and interception options affect whether the expected access lands in poisoned shadow memory.

## Test/Build Signals
- `UNSUPPORTED: target={{.*windows.*}}`
- `REQUIRES: asan-static-runtime`
- `RUN: %clangxx %s -o %t -fsanitize=address -static-libsan && not %run %t 2>&1 | FileCheck %s`
- FileCheck expectations include: `CHECK: replaced new`; `CHECK: replaced delete`; `CHECK: ERROR: AddressSanitizer`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
