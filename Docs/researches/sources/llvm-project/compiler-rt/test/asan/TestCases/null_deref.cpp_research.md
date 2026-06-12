# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/null_deref.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on null dereference reporting; expected diagnostics for SEGV, access-violation.

Source notes/comments that clarify intent:
- FIXME: Static symbols don't show up in PDBs. We can remove this once we start
- using DWARF.
- atos on Mac cannot extract the symbol name correctly. Also, on FreeBSD 9.2
- the demangling function rejects local names with 'L' in front of them.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `NullDeref`
- `main`

## Control Flow
The lit harness has 4 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `defines.h`.
- Lit metadata: RUN=4.
- Compile-time symbols/macros observed: `ATTRIBUTE_NOINLINE`, `FIXME`, `DWARF`, `_MSC_VER`, `ERROR`, `SEGV`, `BOOM`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.

## Risks
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.

## Test/Build Signals
- `RUN: %clangxx_asan -O0 %s -o %t && not %run %t 2>&1 | FileCheck %s`
- `RUN: %clangxx_asan -O1 %s -o %t && not %run %t 2>&1 | FileCheck %s`
- `RUN: %clangxx_asan -O2 %s -o %t && not %run %t 2>&1 | FileCheck %s`
- `RUN: %clangxx_asan -O3 %s -o %t && not %run %t 2>&1 | FileCheck %s`
- FileCheck expectations include: `CHECK: ERROR: AddressSanitizer: {{SEGV|access-violation}} on unknown address`; `CHECK: {{0x0*000.. .*pc 0x.*}}`; `CHECK: {{    #0 0x.* in .*NullDeref.*null_deref.cpp}}`; `CHECK: {{    #1 0x.* in main.*null_deref.cpp}}`; `CHECK: AddressSanitizer can not provide additional info.`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
