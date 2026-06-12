# Research: sources/llvm-project/bolt/test/X86/jt-symbol-disambiguation-3.s

## Purpose
Documents an XFAIL regression for jump-table symbol disambiguation with multiple functions and adjacent rodata tables.

## Important APIs/Data Structures
The source defines `foo`, `_start`, many basic-block labels, and two rodata jump tables `.JT1` and `.JT2` whose entries refer to different functions.

Source-level symbols observed: `foo`, `_start`.

Relevant sections/directives observed: `.rodata`.

## Control Flow
The test is marked `XFAIL: *`; its RUN would strip symbols, link a no-PIE binary, and run BOLT with relocations and reverse block ordering.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- `REQUIRES: system-linux, asserts`
- `XFAIL: *`
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
It integrates jump-table ownership disambiguation, stripped-symbol handling, block reordering, and relocation mode.

## Risks
Because it is expected to fail, the risk area is known unresolved ambiguity where BOLT may assign table entries to the wrong function.

## Test/Build Signals
Primary RUN directives:
- `RUN: llvm-mc -filetype=obj -triple x86_64-unknown-unknown %s -o %t.o`
- `RUN: llvm-strip --strip-unneeded %t.o`
- `RUN: %clang %cflags -no-pie -nostartfiles -nostdlib -lc %t.o -o %t.exe -Wl,-q`
- `RUN: llvm-bolt %t.exe -o %t.exe.bolt --relocs=1 --lite=0 \`
- `RUN:   --reorder-blocks=reverse`

Representative check anchors:
- The test is primarily success/failure driven rather than FileCheck-anchor driven.

