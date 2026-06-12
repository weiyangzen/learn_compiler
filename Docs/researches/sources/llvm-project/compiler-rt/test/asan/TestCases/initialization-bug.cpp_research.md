# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/initialization-bug.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on expected diagnostics for initialization-order-fiasco; observable calls such as printf.

Source notes/comments that clarify intent:
- Test to make sure basic initialization order errors are caught.
- Do not test with optimization -- the error may be optimized away.
- FIXME: https://code.google.com/p/address-sanitizer/issues/detail?id=186
- The structure of the test is:

## Important APIs/Data Structures
Key local definitions observed in the source:
- `initZ`
- `initX`
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `printf`

## Control Flow
The lit harness has 2 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `defines.h`, `cstdio`.
- Lit metadata: RUN=2, XFAIL=1.
- Compile-time symbols/macros observed: `INIT`, `ORDER`, `EXE`, `FIXME`, `ATTRIBUTE_NOINLINE`, `READ`, `PASS`, `NOT`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.

## Test/Build Signals
- `RUN: %clangxx_asan %min_macos_deployment_target=10.11 -O0 %s %p/Helpers/initialization-bug-extra2.cpp -o %t-INIT-ORDER-EXE`
- `RUN: %env_asan_opts=check_initialization_order=true not %run %t-INIT-ORDER-EXE 2>&1 | FileCheck %s`
- `XFAIL: target={{.*windows-msvc.*}}`
- FileCheck expectations include: `CHECK: {{AddressSanitizer: initialization-order-fiasco}}`; `CHECK: {{READ of size .* at 0x.* thread T0}}`; `CHECK: {{0x.* is located 0 bytes inside of global variable .*(y|z).*}}`; `CHECK: registered at:`; `CHECK: 0x{{.*}} in __asan_register_globals`; `CHECK-NOT: PASS`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
