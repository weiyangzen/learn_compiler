# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/stack_use_after_return.cpp
## Purpose
This Windows ASan lit test validates sanitizer behavior against Windows runtime, heap, thread, symbolization, or exception machinery. It focuses on use-after-free or use-after-return reporting; expected diagnostics for stack-use-after-return.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `foo`
- `main`

## Control Flow
The lit harness has 4 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Lit metadata: RUN=4, XFAIL=1.
- Compile-time symbols/macros observed: `WRITE`, `NEXT`, `LINE`, `OFFSET`.

## Integration Points
- Windows ASan lit substitutions, MSVC/clang-cl compilation modes, and CRT linkage options.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- Windows ABI, loader, heap, and symbolization behavior can vary across architectures and CRT modes, so diagnostics may be sensitive to build flags and OS behavior.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.

## Test/Build Signals
- `RUN: %clang_cl_asan %Od %s %Fe%t`
- `RUN: %env_asan_opts=detect_stack_use_after_return=1 not %run %t 2>&1 | FileCheck %s`
- `RUN: %clang_cl_asan %Od %s %Fe%t -fsanitize-address-use-after-return=always`
- `RUN: not %run %t 2>&1 | FileCheck %s`
- `XFAIL: msvc`
- FileCheck expectations include: `CHECK: AddressSanitizer: stack-use-after-return`; `CHECK: WRITE of size 1 at {{.*}} thread T0`; `CHECK-NEXT: {{#0 0x.* in main .*stack_use_after_return.cpp}}:[[@LINE-3]]`; `CHECK: is located in stack of thread T0 at offset [[OFFSET:.*]] in frame`; `CHECK-NEXT: {{#0 0x.* in foo.*stack_use_after_return.cpp}}`; `CHECK: 'stack_buffer'{{.*}} <== Memory access at offset [[OFFSET]] is inside this variable`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
