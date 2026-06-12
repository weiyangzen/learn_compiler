# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/global-location-nodebug.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on global variable poisoning, symbolization, and initialization diagnostics; expected diagnostics for global-buffer-overflow.

Source notes/comments that clarify intent:
- / Same as global-location.cpp, but without debuginfo. In a separate file to
- / allow this test to also run on Windows (which can't be done for the
- / debuginfo variant).
- / Solaris ld -S has different semantics, so enforce -fuse-ld= for

## Important APIs/Data Structures
- No substantial C/C++ APIs are declared; this file is primarily configuration or lit metadata.

## Control Flow
The lit harness has 5 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Lit metadata: RUN=5, XFAIL=2.
- Compile-time symbols/macros observed: `DEBUG`, `NONE`, `GLOB`, `CLASS_STATIC`, `FUNC_STATIC`, `LITERAL`, `GNU`, `SUMMARY`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.

## Test/Build Signals
- `RUN: %clangxx_asan -O2 %S/global-location.cpp -o %t %if target={{.*-windows-msvc.*}} %{ -Wl,/DEBUG:NONE %} %else %{ -Wl,-S %} %if target={{.*-solaris.*}} %{ -fuse-ld= %}`
- `RUN: not %run %t g 2>&1 | FileCheck %s --check-prefix=CHECK --check-prefix=GLOB-NO-G`
- `RUN: not %run %t c 2>&1 | FileCheck %s --check-prefix=CHECK --check-prefix=CLASS_STATIC-NO-G`
- `RUN: not %run %t f 2>&1 | FileCheck %s --check-prefix=CHECK --check-prefix=FUNC_STATIC-NO-G`
- `RUN: not %run %t l 2>&1 | FileCheck %s --check-prefix=CHECK --check-prefix=LITERAL-NO-G`
- `XFAIL: target={{.*solaris.*}}`
- `XFAIL: msvc`
- FileCheck expectations include: `CHECK: AddressSanitizer: global-buffer-overflow`; `CHECK: SUMMARY: AddressSanitizer: global-buffer-overflow`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
