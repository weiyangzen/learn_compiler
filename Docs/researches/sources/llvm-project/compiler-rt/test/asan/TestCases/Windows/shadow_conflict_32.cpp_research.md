# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/shadow_conflict_32.cpp
## Purpose
This Windows ASan lit test validates sanitizer behavior against Windows runtime, heap, thread, symbolization, or exception machinery. It focuses on shadow memory mapping and poisoning behavior; observable calls such as fprintf.

Source notes/comments that clarify intent:
- Load this DLL at the default 32-bit ASan shadow base, and test how we dump
- the process memory layout.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `fprintf`

## Control Flow
The lit harness has 7 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `stdio.h`.
- Lit metadata: RUN=7, REQUIRES=1.
- Compile-time symbols/macros observed: `DLL`, `DBUILD_DLL`, `BUILD_DLL`, `ABORTING`, `DAG`.

## Integration Points
- Windows ASan lit substitutions, MSVC/clang-cl compilation modes, and CRT linkage options.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- Windows ABI, loader, heap, and symbolization behavior can vary across architectures and CRT modes, so diagnostics may be sensitive to build flags and OS behavior.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.

## Test/Build Signals
- `REQUIRES: asan-32-bits`
- `RUN: %clang_cl_asan -DBUILD_DLL %LD %s %Fe%t_dll.dll \`
- `RUN: %if target={{.*-windows-gnu}} %{ \`
- `RUN: -Wl,--image-base,0x30000000,--disable-reloc-section \`
- `RUN: -Wl,--disable-dynamicbase,--out-implib,%t_dll.lib \`
- `RUN: %} %else %{ -link -base:0x30000000 -fixed -dynamicbase:no %}`
- `RUN: %clang_cl_asan %s %Fe%t.exe %t_dll.lib`
- `RUN: not %run %t.exe 2>&1 | FileCheck %s`
- FileCheck expectations include: `CHECK: =={{[0-9:]+}}==Shadow memory range interleaves with an existing memory mapping. ASan cannot proceed correctly. ABORTING.`; `CHECK: =={{[0-9:]+}}==ASan shadow was supposed to be located in the [0x2fff0000-0x3fffffff] range.`; `CHECK: =={{[0-9:]+}}==Dumping process modules`; `CHECK-DAG: {{0x30000000-0x300.....}} {{.*}}\shadow_conflict_32.cpp.tmp_dll.dll`; `CHECK-DAG: {{0x........-0x........}} {{.*}}\shadow_conflict_32.cpp.tmp.exe`; `CHECK-DAG: {{0x........-0x........}} {{.*}}\ntdll.dll`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
