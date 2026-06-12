# Research: sources/llvm-project/bolt/test/X86/issue20.s

## Purpose
Regression test for jump-table movement and unreachable-code elimination around a switch-like table.

## Important APIs/Data Structures
The file defines `main` with computed jump through `jumptbl` and basic blocks `.Lbb1` through `.Lbb4`, plus a `.rodata` jump table.

Source-level symbols observed: `main`, `jumptbl`.

Relevant sections/directives observed: `.rodata`.

## Control Flow
BOLT runs without relocations, with `--jump-tables=move --print-finalized`; checks ensure UCE does not remove blocks and the finalized block has four successors.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- `REQUIRES: system-linux`
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
It integrates jump-table recovery without relocation mode, block successor construction, UCE, and final CFG printing.

## Risks
The original issue would drop reachable jump-table targets or collapse successors, corrupting switch control flow.

## Test/Build Signals
Primary RUN directives:
- `RUN: llvm-mc -filetype=obj -triple x86_64-unknown-unknown \`
- `RUN:   %s -o %t.o`
- `RUN: %clang %cflags -no-pie %t.o -o %t.exe`
- `RUN: llvm-bolt %t.exe --relocs=0 --jump-tables=move --print-finalized \`
- `RUN:    -o %t.out | FileCheck %s`

Representative check anchors:
- `CHECK-NOT: BOLT-INFO: UCE removed {{.*}} blocks and {{.*}} bytes of code`
- `CHECK: Binary Function "main"`
- `CHECK: .LFT{{.*}} (2 instructions, align : 1)`
- `CHECK-NEXT: 00000004:   andq`
- `CHECK-NEXT: 00000008:   jmpq`
- `CHECK-NEXT: Successors: .Ltmp{{.*}}, .Ltmp{{.*}}, .Ltmp{{.*}}, .Ltmp{{.*}}`

