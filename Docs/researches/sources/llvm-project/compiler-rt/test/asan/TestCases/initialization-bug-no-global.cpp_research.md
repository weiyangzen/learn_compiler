# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/initialization-bug-no-global.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on global variable poisoning, symbolization, and initialization diagnostics; expected diagnostics for initialization-order-fiasco; observable calls such as printf.

Source notes/comments that clarify intent:
- Do not test with optimization -- the error may be optimized away.
- FIXME: https://code.google.com/p/address-sanitizer/issues/detail?id=186
- Fails on some Darwin bots, probably iOS.
- Strict init order checking is not supported on AIX

## Important APIs/Data Structures
Key local definitions observed in the source:
- `__attribute__`
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `printf`

## Control Flow
The lit harness has 2 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `stdio.h`.
- Lit metadata: RUN=2, UNSUPPORTED=1, XFAIL=2.
- Compile-time symbols/macros observed: `FIXME`, `AIX`, `PASS`, `NOT`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.

## Test/Build Signals
- `RUN: %clangxx_asan %min_macos_deployment_target=10.11 -O0 %s %p/Helpers/initialization-bug-extra.cpp -o %t`
- `RUN: %env_asan_opts=check_initialization_order=true:strict_init_order=true not %run %t 2>&1 | FileCheck %s`
- `XFAIL: target={{.*windows-msvc.*}}`
- `XFAIL: ios`
- `UNSUPPORTED: target={{.*aix.*}}`
- FileCheck expectations include: `CHECK: AddressSanitizer: initialization-order-fiasco`; `CHECK-NOT: PASS`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
