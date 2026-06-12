# Research: sources/llvm-project/bolt/test/X86/issue26.s

## Purpose
Regression test for secondary entry points and CFG validity when one symbol starts inside another function.

## Important APIs/Data Structures
The source defines `XYZ`, a label region that corresponds to `FUNC`, and `main`; checks expect a secondary entry point named `FUNC` in `XYZ`.

Source-level symbols observed: `XYZ`, `FUNC`, `main`.

Relevant sections/directives observed: the test relies mainly on default text/data sections and lit commands.

## Control Flow
BOLT prints CFG with relocations and must not warn that `XYZ` has an invalid CFG at `.LBB0`.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- `REQUIRES: system-linux`
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
This integrates symbol-at-offset handling, secondary entry point creation, relocation processing, and CFG validation.

## Risks
Misclassifying the inner symbol as a separate overlapping function can produce invalid CFG warnings or duplicate code ownership.

## Test/Build Signals
Primary RUN directives:
- `RUN: llvm-mc -filetype=obj -triple x86_64-unknown-unknown \`
- `RUN:   %s -o %t.o`
- `RUN: %clang %cflags %t.o -o %t.exe -Wl,-q`
- `RUN: llvm-bolt %t.exe --relocs --print-cfg -o %t.out 2>&1 \`
- `RUN:    | FileCheck %s`

Representative check anchors:
- `CHECK-NOT: BOLT-WARNING: CFG invalid in XYZ @ .LBB0`
- `CHECK: Binary Function "XYZ"`
- `CHECK: .Ltmp{{.*}} (1 instructions, align : 1)`
- `CHECK-NEXT: Secondary Entry Point: FUNCat{{.*}}`

