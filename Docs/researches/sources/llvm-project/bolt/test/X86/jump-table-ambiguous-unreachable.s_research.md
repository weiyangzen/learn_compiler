# Research: sources/llvm-project/bolt/test/X86/jump-table-ambiguous-unreachable.s

## Purpose
Checks that BOLT updates ambiguous jump-table entries even when some entries target unreachable or external blocks.

## Important APIs/Data Structures
The source defines `_start`, `foo`, `bar`, and a global `jump_table` interleaving entries for `bar`, local labels, the function entry block, and unreachable-style targets.

Source-level symbols observed: `_start`, `foo`, `bar`, `jump_table`.

Relevant sections/directives observed: `.rodata`.

## Control Flow
BOLT prints normalized `foo`; checks expect an indirect jump annotated as a jump table, multiple successors, and a printed jump-table entry list preserving ambiguous `bar` entries.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- `REQUIRES: system-linux`
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
This integrates jump-table reconstruction, ambiguous entry ownership, unreachable block handling, and successor emission.

## Risks
The risk is either dropping ambiguous entries or resolving them all to the local function, changing indirect-branch target semantics.

## Test/Build Signals
Primary RUN directives:
- `RUN: llvm-mc -filetype=obj -triple x86_64-unknown-unknown %s -o %t.o`
- `RUN: %clang %cflags %t.o -o %t.exe -no-pie -Wl,-q`
- `RUN: llvm-bolt %t.exe --print-normalized --print-only=foo -o %t.out \`
- `RUN:   2>&1 | FileCheck %s`

Representative check anchors:
- `CHECK: jmpq {{.*}} # JUMPTABLE`
- `CHECK-NEXT: Successors: {{.*}}, {{.*}}, {{.*}}, {{.*}}, {{.*}}`
- `CHECK: Jump table {{.*}} for function foo`
- `CHECK-NEXT: 0x{{.*}} : bar`
- `CHECK-NEXT: 0x{{.*}} :`
- `CHECK-NEXT: 0x{{.*}} : bar`
- `CHECK-NEXT: 0x{{.*}} :`
- `CHECK-NEXT: 0x{{.*}} :`

