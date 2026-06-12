# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/debug_ppc64_mapping.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on ASan debug helper interfaces and report inspection; observable calls such as printf.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
- `kernel:`
Runtime, libc, platform, or sanitizer APIs used:
- `printf`

## Control Flow
The lit harness has 3 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `stdio.h`.
- Lit metadata: RUN=3, REQUIRES=1.
- Compile-time symbols/macros observed: `PPC64`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.

## Test/Build Signals
- `RUN: %clang_asan -O0 %s -o %t`
- `RUN: %env_asan_opts=verbosity=0 %run %t 2>&1 | FileCheck %s --check-prefix=CHECK-PPC64-V0`
- `RUN: %env_asan_opts=verbosity=2 %run %t 2>&1 | FileCheck %s --check-prefix=CHECK-PPC64`
- `REQUIRES: powerpc64-target-arch`
- FileCheck expectations include: `CHECK-PPC64: || \`[{{0x200|0x180|0x0a0|0x040}}000000000, {{0x7ff|0x3ff|0x0ff}}fffffffff]\` || HighMem    ||`; `CHECK-PPC64: || \`[{{0x140|0x130|0x034|0x028}}000000000, {{0x1ff|0x17f|0x09f|0x03f}}fffffffff]\` || HighShadow ||`; `CHECK-PPC64: || \`[{{0x120|0x024|0x024}}000000000, {{0x12f|0x13f|0x033|0x027}}fffffffff]\` || ShadowGap  ||`; `CHECK-PPC64: || \`[{{0x100|0x020}}000000000, {{0x11f|0x023}}fffffffff]\`       || LowShadow  ||`; `CHECK-PPC64: || \`[0x000000000000, {{0x0ff|0x01f}}fffffffff]\`       || LowMem     ||`; `CHECK-PPC64-V0: ppc64 eyecatcher`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
