# Research: sources/llvm-project/bolt/test/X86/entry-point-fallthru.s

## Purpose
Checks that perf data aggregation accepts fallthrough traces that span function entry points.

## Important APIs/Data Structures
The test defines `main` with vector and arithmetic instructions, label `next`, conditional branch label `Ljmp`, and a pre-aggregated trace annotation.

Source-level symbols observed: `main`.

Relevant sections/directives observed: the test relies mainly on default text/data sections and lit commands.

## Control Flow
`perf2bolt --pa` consumes linked fdata and must report zero mismatching traces; the produced fdata must contain the expected edges across offsets including the entry edge.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- No explicit REQUIRES/XFAIL/UNSUPPORTED directive appears in the listed file.
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
It integrates perf2bolt trace aggregation, disassembly offset mapping, and entry-point/fallthrough edge construction.

## Risks
The failure mode is rejecting valid traces because an edge crosses the nominal entry boundary or because instruction offsets are miscomputed.

## Test/Build Signals
Primary RUN directives:
- `RUN: llvm-mc -filetype=obj -triple x86_64-unknown-unknown %s -o %t.o`
- `RUN: ld.lld %t.o -o %t`
- `RUN: link_fdata %s %t %t.preagg PREAGG`
- `RUN: perf2bolt %t -p %t.preagg --pa -o %t.fdata | FileCheck %s`
- `RUN: FileCheck %s --check-prefix=CHECK-FDATA --input-file %t.fdata`

Representative check anchors:
- `CHECK: traces mismatching disassembled function contents: 0`
- `CHECK-FDATA: 1 main 0 1 main 6 0 1`
- `CHECK-FDATA-NEXT: 1 main e 1 main 11 0 1`
- `CHECK-FDATA-NEXT: 1 main 11 1 main 0 0 1`

