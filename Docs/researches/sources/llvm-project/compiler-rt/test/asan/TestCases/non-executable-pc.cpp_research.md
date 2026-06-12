# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/non-executable-pc.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on expected diagnostics for SEGV, access-violation; observable calls such as assert.

Source notes/comments that clarify intent:
- Not every OS lists every memory region in MemoryMappingLayout.
- This is limited to x86_64 because some architectures (e.g. the s390 before
- the z14) don't support NX mappings and others like PowerPC use function
- descriptors.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `assert`

## Control Flow
The lit harness has 3 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `assert.h`.
- Lit metadata: RUN=3, REQUIRES=1.
- Compile-time symbols/macros observed: `NON_EXEC`, `DEADLYSIGNAL`, `SEGV`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.
- Allocator quarantine, redzone size, and interception options affect whether the expected access lands in poisoned shadow memory.

## Test/Build Signals
- `RUN: %clangxx_asan %s -o %t`
- `RUN: not %run %t 0 2>&1 | FileCheck %s`
- `RUN: not %run %t n 2>&1 | FileCheck %s -check-prefix=CHECK -check-prefix=NON_EXEC`
- `REQUIRES: x86-target-arch && (linux || freebsd || netbsd)`
- FileCheck expectations include: `CHECK: DEADLYSIGNAL`; `CHECK: {{AddressSanitizer: (SEGV|access-violation).*(address|pc) }}`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
