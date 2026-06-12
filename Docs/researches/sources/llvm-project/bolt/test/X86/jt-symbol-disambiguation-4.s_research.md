# Research: sources/llvm-project/bolt/test/X86/jt-symbol-disambiguation-4.s

## Purpose
Checks jump-table disambiguation when a normal data object precedes a jump table in the same rodata region.

## Important APIs/Data Structures
The file defines `main`, `foo`, global object `c`, and `.LJTI2_0`; `main` references `c+17(%rax)` while `foo` uses the actual jump table.

Source-level symbols observed: `main`, `c`.

Relevant sections/directives observed: `.rodata`.

## Control Flow
BOLT prints normalized output for `main` and `foo/1`; checks require `main` to keep a data load from `c+17` and `foo` to show a `# JUMPTABLE` indirect jump.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- `REQUIRES: system-linux`
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
This integrates rodata symbol disambiguation, function selection by disambiguated name, and normalized CFG printing.

## Risks
A bad classifier could treat the data object as a jump table or merge the jump table into the data symbol.

## Test/Build Signals
Primary RUN directives:
- `RUN: llvm-mc -filetype=obj -triple x86_64-unknown-unknown %s -o %t.o`
- `RUN: %clang %cflags -no-pie %t.o -o %t.exe -Wl,-q`
- `RUN: llvm-bolt --funcs=main,foo/1 %t.exe -o %t.exe.bolt --print-normalized \`
- `RUN:   2>&1 | FileCheck %s`

Representative check anchors:
- `CHECK: Binary Function "main`
- `CHECK: movl	c+17(%rax), %edx`
- `CHECK: Binary Function "foo`
- `CHECK: jmpq	*{{.*}} # JUMPTABLE`

