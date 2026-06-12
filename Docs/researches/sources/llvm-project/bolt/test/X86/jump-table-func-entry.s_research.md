# Research: sources/llvm-project/bolt/test/X86/jump-table-func-entry.s

## Purpose
Checks jump-table processing when one table entry points at the function start/basic-block entry.

## Important APIs/Data Structures
The file defines `_start`, `foo`, internal labels, and a rodata table with entries including `.LBB00`, the initial block.

Source-level symbols observed: `_start`, `foo`.

Relevant sections/directives observed: `.rodata`.

## Control Flow
BOLT normalized output for `foo` must mark the indirect branch as a jump table and list five local entries, including the function-entry target.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- `REQUIRES: system-linux`
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
This integrates jump-table target validation with function-entry symbols and basic-block successor construction.

## Risks
A table entry to the function start can be mistaken for an interprocedural target or rejected as non-local.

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
- `CHECK-NEXT: 0x{{.*}} :`
- `CHECK-NEXT: 0x{{.*}} :`
- `CHECK-NEXT: 0x{{.*}} :`
- `CHECK-NEXT: 0x{{.*}} :`
- `CHECK-NEXT: 0x{{.*}} :`

