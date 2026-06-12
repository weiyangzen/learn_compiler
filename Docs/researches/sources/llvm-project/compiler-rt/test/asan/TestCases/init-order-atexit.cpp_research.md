# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/init-order-atexit.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on process-exit callback and sanitizer statistics behavior; observable calls such as exit, printf.

Source notes/comments that clarify intent:
- Test for the following situation:
- (1) global A is constructed.
- (2) exit() is called during construction of global B.
- (3) destructor of A reads uninitialized global C from another module.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `A`
- `B`
Types declared in the file:
- `A`
- `B`
Runtime, libc, platform, or sanitizer APIs used:
- `exit`
- `printf`

## Control Flow
The lit harness has 2 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `stdio.h`, `stdlib.h`.
- Lit metadata: RUN=2, XFAIL=1.
- Compile-time symbols/macros observed: `FIXME`, `PASSED`, `NOT`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.

## Test/Build Signals
- `RUN: %clangxx_asan -O0 %s %p/Helpers/init-order-atexit-extra.cpp -o %t`
- `RUN: %env_asan_opts=strict_init_order=true not %run %t 2>&1 | FileCheck %s`
- `XFAIL: target={{.*-windows-gnu}}`
- FileCheck expectations include: `CHECK-NOT: AddressSanitizer`; `CHECK: PASSED`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
