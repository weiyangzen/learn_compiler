# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/report_after_syminitialize.cpp
## Purpose
This Windows ASan lit test validates sanitizer behavior against Windows runtime, heap, thread, symbolization, or exception machinery. It focuses on expected diagnostics for access-violation; observable calls such as SymInitialize.

Source notes/comments that clarify intent:
- This test works on both MSVC and MinGW targets, but they require different
- build commands. By default we use DWARF debug info on MinGW and dbghelp does
- not support it, so we need to specify extra flags to get the compiler to
- generate PDB debug info.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `SymInitialize`

## Control Flow
The lit harness has 2 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `windows.h`, `dbghelp.h`.
- Lit metadata: RUN=2.
- Compile-time symbols/macros observed: `MSVC`, `DWARF`, `PDB`, `RTL`, `ERROR`, `WRITE`, `HINT`, `WARNING`, `LINE`.

## Integration Points
- Windows ASan lit substitutions, MSVC/clang-cl compilation modes, and CRT linkage options.
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- Windows SDK APIs for loader, heap, exception, symbol, or thread behavior.

## Risks
- Windows ABI, loader, heap, and symbolization behavior can vary across architectures and CRT modes, so diagnostics may be sensitive to build flags and OS behavior.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.

## Test/Build Signals
- `RUN: %clangxx_asan %if target={{.*-windows-gnu}} %{ -gcodeview -gcolumn-info -Wl,--pdb= -ldbghelp %} -O0 %s -o %t`
- `RUN: %env_asan_opts=external_symbolizer_path=non-existent\\\\asdf not %run %t 2>&1 | FileCheck %s`
- FileCheck expectations include: `CHECK: ERROR: AddressSanitizer: access-violation on unknown address`; `CHECK: The signal is caused by a WRITE memory access.`; `CHECK: HINT: address points to the zero page.`; `CHECK: {{WARNING: .*DbgHelp}}`; `CHECK: {{WARNING: Failed to use and restart external symbolizer}}`; `CHECK: {{#0 0x.* in main.*report_after_syminitialize.cpp:}}[[@LINE-6]]`; `CHECK: AddressSanitizer can not provide additional info.`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
