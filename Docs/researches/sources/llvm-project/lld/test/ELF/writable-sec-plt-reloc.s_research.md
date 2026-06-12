# Research: sources/llvm-project/lld/test/ELF/writable-sec-plt-reloc.s

## Purpose
This lit regression test covers ELF linker regression behavior for `writable-sec-plt-reloc.s`. The checked contract includes relocation or access forms such as `R_X86_64_JUMP_SLOT`, `JUMP_SLOT`.

## Important APIs/Data Structures
- assembler/source directives: `.section`, `.global`, `.long`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `-sec-plt-reloc.s`, `-shared`, `-readelf`, `--symbols`.
- relocation/symbol access forms: `R_X86_64_JUMP_SLOT`, `JUMP_SLOT`.
- ELF sections or synthetic sections referenced: `.bar`.
- symbols, labels, or IR functions under test: `_start`.

## Control Flow
- Lit drives the test through: `llvm-mc %s -o %t.o -filetype=obj -triple=x86_64-pc-linux; llvm-mc %p/Inputs/writable-sec-plt-reloc.s -o %t2.o -filetype=obj -triple=x86_64-pc-linux; ld.lld %t2.o -o %t2.so -shared; ld.lld %t.o %t2.so -o %t; ... (5 RUN lines total)`.
- Assembly or IR execution shape is represented by labels/functions: `_start`.
- FileCheck expectation groups include `CHECK`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-pc-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`.
- external fixture inputs referenced: `%p/Inputs/writable-sec-plt-reloc.s`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.

## Risks
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.

## Test/Build Signals
- RUN lines: 5; FileCheck/expectation lines mentioning CHECK: 2.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: yes.
- The report is based only on this source file and its embedded lit/FileCheck specification.
