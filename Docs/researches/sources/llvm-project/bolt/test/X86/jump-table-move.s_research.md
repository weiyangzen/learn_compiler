# Research: sources/llvm-project/bolt/test/X86/jump-table-move.s

## Purpose
Tests jump-table movement in the presence of a cold fragment that references a parent hot block.

## Important APIs/Data Structures
The fixture defines `main`, `main.cold.1`, and `JUMP_TABLE` with entries pointing back to `LBB0` in `main`.

Source-level symbols observed: `main`, `main.cold.1`, `JUMP_TABLE`.

Relevant sections/directives observed: the test relies mainly on default text/data sections and lit commands.

## Control Flow
BOLT with `--jump-tables=move` must avoid unclaimed PC-relative relocations, mark the cold fragment as a fragment of `main`, then warn that both functions are ignored.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- `REQUIRES: system-linux`
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
This integrates fragment detection, moved jump-table data, PC-relative data relocation accounting, and lite-disabled output.

## Risks
Moving the table can strand relocations or mis-handle a fragment-to-parent edge if ownership is not established first.

## Test/Build Signals
Primary RUN directives:
- `RUN: llvm-mc -filetype=obj -triple x86_64-unknown-unknown %s -o %t.o`
- `RUN: %clang %cflags -no-pie %t.o -o %t.exe -Wl,-q`
- `RUN: llvm-bolt %t.exe -o %t.out --lite=0 -v=1 --jump-tables=move 2>&1 | FileCheck %s`

Representative check anchors:
- `CHECK-NOT: unclaimed PC-relative relocations left in data`
- `CHECK: BOLT-INFO: marking main.cold.1 as a fragment of main`
- `CHECK: BOLT-WARNING: Ignoring main.cold.1`
- `CHECK: BOLT-WARNING: Ignoring main`

