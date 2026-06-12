# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/strcat-overlap.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on libc string interceptor behavior and strict string checks; observable calls such as strcat.

Source notes/comments that clarify intent:
- This test when run with suppressions invokes undefined
- behavior which can cause all sorts of bad things to happen
- depending on how strcat() is implemented. For now only run
- on platforms where we know the test passes.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `bad_function`
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `strcat`

## Control Flow
The lit harness has 8 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `defines.h`, `string.h`.
- Lit metadata: RUN=8, REQUIRES=1, UNSUPPORTED=2.
- Compile-time symbols/macros observed: `ATTRIBUTE_NOINLINE`, `LINE`, `BOOM`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- Libc or CRT implementation details can alter interceptor call paths and read sizes, especially under strict string checking.

## Test/Build Signals
- `RUN: %clangxx_asan -O0 -fno-builtin %s -o %t`
- `RUN: not %run %t 2>&1 | FileCheck %s`
- `RUN: echo "interceptor_via_fun:bad_function" > %t.supp`
- `RUN: %env_asan_opts=suppressions='"%t.supp"' %run %t`
- `RUN: echo "interceptor_name:strcat" > %t.supp`
- `RUN: %clangxx_asan -O1 -fno-builtin %s -o %t`
- `RUN: %clangxx_asan -O2 -fno-builtin %s -o %t`
- `RUN: %clangxx_asan -O3 -fno-builtin %s -o %t`
- `REQUIRES: x86_64h-darwin || x86_64-darwin || i386-darwin || x86_64-linux || i386-linux`
- `UNSUPPORTED: target={{.*windows-msvc.*}}`
- `UNSUPPORTED: android`
- FileCheck expectations include: `CHECK: strcat-param-overlap: memory ranges`; `CHECK: [{{0x.*,[ ]*0x.*}}) and [{{0x.*,[ ]*0x.*}}) overlap`; `CHECK: {{#0 0x.* in .*strcat}}`; `CHECK: {{#1 0x.* in bad_function.*strcat-overlap.cpp:}}[[@LINE+2]]`; `CHECK: {{#2 0x.* in main .*strcat-overlap.cpp:}}[[@LINE+5]]`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
