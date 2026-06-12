# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/pass-struct-byval-uar.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on libc string interceptor behavior and strict string checks; expected diagnostics for stack-use-after-return; observable calls such as fprintf.

Source notes/comments that clarify intent:
- Test that use-after-return works with arguments passed by value.
- On several architectures, the IR does not use byval arguments for foo() and
- instead creates a copy in main() and gives foo() a pointer to the copy.  In
- that case, ASAN has nothing to poison on return from foo() and will not

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
Types declared in the file:
- `A`
Runtime, libc, platform, or sanitizer APIs used:
- `fprintf`

## Control Flow
The lit harness has 9 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `cstdio`.
- Lit metadata: RUN=9, REQUIRES=1.
- Compile-time symbols/macros observed: `UAR`, `ASAN`, `NOT`, `ERROR`, `WRITE`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.

## Test/Build Signals
- `RUN: %clangxx_asan -O0 %s -o %t`
- `RUN: %env_asan_opts=detect_stack_use_after_return=0 %run %t 2>&1 | \`
- `RUN: FileCheck --check-prefix=CHECK-NO-UAR %s`
- `RUN: not %env_asan_opts=detect_stack_use_after_return=1 %run %t 2>&1 | \`
- `RUN: FileCheck --check-prefix=CHECK-UAR %s`
- `RUN: %clangxx_asan -O0 %s -o %t -fsanitize-address-use-after-return=never && \`
- `RUN: %run %t 2>&1 | FileCheck --check-prefix=CHECK-NO-UAR %s`
- `RUN: %clangxx_asan -O0 %s -o %t -fsanitize-address-use-after-return=always && \`
- `RUN: not %run %t 2>&1 | FileCheck --check-prefix=CHECK-UAR %s`
- `REQUIRES: x86_64-target-arch, linux, !android`
- FileCheck expectations include: `CHECK-NO-UAR-NOT: ERROR: AddressSanitizer: stack-use-after-return`; `CHECK-NO-UAR-NOT: WRITE of size 4 at`; `CHECK-NO-UAR-NOT: Memory access at offset {{[0-9]+}} is inside this variable`; `CHECK-UAR: ERROR: AddressSanitizer: stack-use-after-return`; `CHECK-UAR: WRITE of size 4 at`; `CHECK-UAR: Memory access at offset {{[0-9]+}} is inside this variable`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
