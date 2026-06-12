# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/null_deref_multiple_dlls.cpp
## Purpose
This Windows ASan lit test validates sanitizer behavior against Windows runtime, heap, thread, symbolization, or exception machinery. It focuses on null dereference reporting; expected diagnostics for access-violation.

Source notes/comments that clarify intent:
- Make sure everything works even if the main module doesn't have any stack
- variables, thus doesn't explicitly reference any symbol exported by the
- runtime thunk.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
- `__declspec`
- `NullDeref`

## Control Flow
The lit harness has 6 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `../defines.h`, `malloc.h`, `string.h`.
- Lit metadata: RUN=6.
- Compile-time symbols/macros observed: `DDLL1`, `DDLL2`, `DEXE`, `EXE`, `DLL1`, `DLL2`, `ATTRIBUTE_NOINLINE`, `ERROR`, `BOOM`, `LINE`.

## Integration Points
- Windows ASan lit substitutions, MSVC/clang-cl compilation modes, and CRT linkage options.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.

## Risks
- Windows ABI, loader, heap, and symbolization behavior can vary across architectures and CRT modes, so diagnostics may be sensitive to build flags and OS behavior.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.
- Allocator quarantine, redzone size, and interception options affect whether the expected access lands in poisoned shadow memory.

## Test/Build Signals
- `RUN: %clang_cl_asan %LD %Od -DDLL1 %s %Fe%t1.dll \`
- `RUN: %if target={{.*-windows-gnu}} %{ -Wl,--out-implib,%t1.lib %}`
- `RUN: %clang_cl_asan %LD %Od -DDLL2 %s %Fe%t2.dll \`
- `RUN: %if target={{.*-windows-gnu}} %{ -Wl,--out-implib,%t2.lib %}`
- `RUN: %clang_cl_asan %Od -DEXE %s %t1.lib %t2.lib %Fe%t`
- `RUN: not %run %t 2>&1 | FileCheck %s`
- FileCheck expectations include: `CHECK: ERROR: AddressSanitizer: access-violation on unknown address`; `CHECK: {{0x0*000.. .*pc 0x.*}}`; `CHECK: {{    #1 0x.* in foo2.*null_deref_multiple_dlls.cpp:}}[[@LINE-1]]`; `CHECK: AddressSanitizer can not provide additional info.`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
