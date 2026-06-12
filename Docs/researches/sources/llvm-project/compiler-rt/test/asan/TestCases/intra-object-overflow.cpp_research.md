# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/intra-object-overflow.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on observable calls such as atoi.

Source notes/comments that clarify intent:
- FIXME: fix 32-bits.
- FIXME: Implement ASan intra-object padding in Clang's MS record layout

## Important APIs/Data Structures
Key local definitions observed in the source:
- `Foo`
- `set`
- `main`
Types declared in the file:
- `Foo`
Runtime, libc, platform, or sanitizer APIs used:
- `atoi`

## Control Flow
The lit harness has 3 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `stdio.h`, `stdlib.h`.
- Lit metadata: RUN=3, REQUIRES=1, UNSUPPORTED=1.
- Compile-time symbols/macros observed: `FIXME`, `ERROR`, `LINE`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- Allocator quarantine, redzone size, and interception options affect whether the expected access lands in poisoned shadow memory.

## Test/Build Signals
- `RUN: %clangxx_asan -O0 -fsanitize-address-field-padding=1  %s -o %t`
- `RUN: not %run %t 11 2>&1 | FileCheck %s`
- `RUN: %run %t 10`
- `REQUIRES: asan-64-bits, shadow-scale-3`
- `UNSUPPORTED: target={{.*windows-msvc.*}}`
- FileCheck expectations include: `CHECK: ERROR: AddressSanitizer: intra-object-overflow`; `CHECK: #0 {{.*}}Foo::set{{.*}}intra-object-overflow.cpp:[[@LINE-2]]`; `CHECK: #1 {{.*}}main{{.*}}intra-object-overflow.cpp:[[@LINE-1]]`; `CHECK: is located 84 bytes inside of 128-byte region`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
