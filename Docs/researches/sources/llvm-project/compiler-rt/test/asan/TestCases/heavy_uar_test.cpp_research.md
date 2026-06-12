# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/heavy_uar_test.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on expected diagnostics for stack-use-after-return; observable calls such as memset, atoi.

Source notes/comments that clarify intent:
- Most Windows linkers set stack size default to 1 MB. Bump it up to 8 MB.
- FIXME: Fix this test under GCC.
- FIXME: Fix this test for dynamic runtime on arm linux.
- Prevent the crash dialog from showing in case something bad like a stack

## Important APIs/Data Structures
Key local definitions observed in the source:
- `RecursiveFunctionWithStackFrame`
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `memset`
- `atoi`

## Control Flow
The lit harness has 4 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `defines.h`, `stdio.h`, `stdlib.h`, `string.h`, `windows.h`.
- Lit metadata: RUN=4, REQUIRES=1, UNSUPPORTED=2.
- Compile-time symbols/macros observed: `DEFINE`, `STACK`, `FIXME`, `GCC`, `_WIN32`, `ATTRIBUTE_NOINLINE`, `SEM_FAILCRITICALERRORS`, `SEM_NOGPFAULTERRORBOX`, `ERROR`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- Windows SDK APIs for loader, heap, exception, symbol, or thread behavior.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.

## Test/Build Signals
- `RUN: %clangxx_asan %{stack} -O0 %s -o %t && %env_asan_opts=detect_stack_use_after_return=1 not %run %t 2>&1 | FileCheck %s`
- `RUN: %clangxx_asan %{stack} -O2 %s -o %t && %env_asan_opts=detect_stack_use_after_return=1 not %run %t 2>&1 | FileCheck %s`
- `RUN: %clangxx_asan %{stack} -O0 %s -o %t -fsanitize-address-use-after-return=always && not %run %t 2>&1 | FileCheck %s`
- `RUN: %clangxx_asan %{stack} -O2 %s -o %t -fsanitize-address-use-after-return=always && not %run %t 2>&1 | FileCheck %s`
- `REQUIRES: Clang`
- `UNSUPPORTED: (arm-linux || armhf-linux) && asan-dynamic-runtime`
- `UNSUPPORTED: ios`
- FileCheck expectations include: `CHECK: ERROR: AddressSanitizer: stack-use-after-return on address`; `CHECK: is located in stack of thread T0 at offset {{116|132}} in frame`; `CHECK: in LeakStack{{.*}}heavy_uar_test.cpp:`; `CHECK: [{{16|32}}, {{1040|1056}}) 'x'`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
