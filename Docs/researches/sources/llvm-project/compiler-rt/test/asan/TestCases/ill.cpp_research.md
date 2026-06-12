# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/ill.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario.

Source notes/comments that clarify intent:
- Test the handle_sigill option.
- note: test is limited to i386 only ("asan-32-bits") when using "real" MSVC
- see the requires clause above
- Sometimes on Windows this test generates a WER fault dialog. Suppress that.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`

## Control Flow
The lit harness has 2 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `windows.h`.
- Lit metadata: RUN=2, REQUIRES=1.
- Compile-time symbols/macros observed: `CHECK0`, `CHECK1`, `MSVC`, `_WIN32`, `_MSC_VER`, `WER`, `UINT`, `SEM_FAILCRITICALERRORS`, `SEM_NOGPFAULTERRORBOX`, `SEM_NOOPENFILEERRORBOX`, `NOT`, `ERROR`, `ILL`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- Windows SDK APIs for loader, heap, exception, symbol, or thread behavior.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.

## Test/Build Signals
- `RUN: %clangxx_asan %s -o %t && %env_asan_opts=handle_sigill=0 not --crash %run %t 2>&1 | FileCheck %s --check-prefix=CHECK0`
- `RUN: %clangxx_asan %s -o %t && %env_asan_opts=handle_sigill=1 not %run %t 2>&1 | FileCheck %s --check-prefix=CHECK1`
- `REQUIRES: x86-target-arch && (!MSVC || asan-32-bits)`
- FileCheck expectations include: `CHECK0-NOT: ERROR: AddressSanitizer`; `CHECK1: ERROR: AddressSanitizer: {{ILL|illegal-instruction}} on unknown address {{0x0*}}`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
