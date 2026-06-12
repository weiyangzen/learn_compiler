# Research: sources/llvm-project/bolt/test/X86/dynrelocs.s

## Purpose
Reproduces a dynamic-relocation placement bug when `-jump-tables=move` creates a new rodata section.

## Important APIs/Data Structures
The fixture has a hot `_start` with a jump table, `.rodata` containing both a dynamic object reference `.quad bar + 16` and jump-table entries, plus linked helper `define_bar.s`.

Source-level symbols observed: `_start`.

Relevant sections/directives observed: `.rodata`.

## Control Flow
BOLT moves jump tables and must keep the `R_X86_64_64 bar 0x10` relocation against `.bolt.org.rodata`, not the newly created jump-table `.rodata`.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- `REQUIRES: system-linux`
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
It integrates BOLT's rodata cloning, jump-table movement, dynamic relocation section emission, and linker behavior with `-z notext`.

## Risks
If section attribution is wrong, the loader patches the wrong address and read-only dynamic data becomes corrupt at runtime.

## Test/Build Signals
Primary RUN directives:
- `RUN: llvm-mc -filetype=obj -triple x86_64-unknown-linux \`
- `RUN:   %s -o %t.o`
- `RUN: link_fdata %s %t.o %t.fdata`
- `RUN: llvm-mc -filetype=obj -triple x86_64-unknown-linux \`
- `RUN:   %p/Inputs/define_bar.s -o %t.2.o`
- `RUN: llvm-strip --strip-unneeded %t.o`
- `RUN: ld.lld %t.2.o -o %t.so -shared`
- `RUN: ld.lld -z notext %t.o -o %t.exe -q  %t.so`

Representative check anchors:
- The test is primarily success/failure driven rather than FileCheck-anchor driven.

