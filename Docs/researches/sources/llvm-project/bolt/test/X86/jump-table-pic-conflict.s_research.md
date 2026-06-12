# Research: sources/llvm-project/bolt/test/X86/jump-table-pic-conflict.s

## Purpose
Checks PIC jump-table conflicts where first entries of one function's table can resemble references belonging to another function.

## Important APIs/Data Structures
The source defines `_start`, `func_b`, strings, and two PIC-style tables `.LJT1` and `.LJT2` encoded as 32-bit offsets from each table base.

Source-level symbols observed: `_start`, `func_b`.

Relevant sections/directives observed: the test relies mainly on default text/data sections and lit commands.

## Control Flow
Profile data and a custom linker script drive BOLT in relocation lite mode; `llvm-readelf -S` must show `.bolt.org.rodata`, indicating original rodata preservation around table movement/conflict handling.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- `REQUIRES: system-linux`
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
This integrates PIC jump-table recognition, linker-script layout, profile-driven lite rewriting, and rodata cloning.

## Risks
A conflict can make BOLT claim the wrong table base or rewrite offsets relative to the wrong table, breaking switch dispatch.

## Test/Build Signals
Primary RUN directives:
- `RUN: llvm-mc -filetype=obj -triple x86_64-unknown-unknown \`
- `RUN:   %s -o %t.o`
- `RUN: link_fdata %s %t.o %t.fdata`
- `RUN: llvm-strip --strip-unneeded %t.o`
- `RUN: ld.lld %t.o -o %t.exe -q -T %S/Inputs/jt-pic-linkerscript.ld`
- `RUN: llvm-bolt %t.exe -relocs -o %t.out -data %t.fdata \`
- `RUN:     -lite=1`
- `RUN: llvm-readelf -S %t.out | FileCheck --check-prefix=CHECK %s`

Representative check anchors:
- `CHECK: [{{.*}}] .bolt.org.rodata`

