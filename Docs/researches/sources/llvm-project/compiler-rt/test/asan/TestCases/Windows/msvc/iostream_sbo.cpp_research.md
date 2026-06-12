# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/msvc/iostream_sbo.cpp
## Purpose
This MSVC-specific Windows ASan test validates sanitizer behavior when code is compiled or linked with Microsoft compiler/runtime conventions. It focuses on libc string interceptor behavior and strict string checks; expected diagnostics for stack-buffer-overflow.

Source notes/comments that clarify intent:
- First, check this works with the default ignorelist:
- Then, make sure it still works when a user uses their own ignorelist file:

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`

## Control Flow
The lit harness has 4 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `iostream`.
- Lit metadata: RUN=4.
- Compile-time symbols/macros observed: `NOT`, `ADDR`.

## Integration Points
- Windows ASan lit substitutions, MSVC/clang-cl compilation modes, and CRT linkage options.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.

## Risks
- Windows ABI, loader, heap, and symbolization behavior can vary across architectures and CRT modes, so diagnostics may be sensitive to build flags and OS behavior.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.

## Test/Build Signals
- `RUN: %clang_cl_asan -Od %s -Fe%t`
- `RUN: echo "42" | %run %t 2>&1 | FileCheck %s`
- `RUN: %clang_cl_asan -Od %s -fsanitize-ignorelist=%p/../../Helpers/initialization-ignorelist.txt -Fe%t2`
- `RUN: echo "42" | %run %t2 2>&1 | FileCheck %s`
- FileCheck expectations include: `CHECK: Type i:`; `CHECK-NOT: AddressSanitizer: stack-buffer-overflow on address [[ADDR:0x[0-9a-f]+]]`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
