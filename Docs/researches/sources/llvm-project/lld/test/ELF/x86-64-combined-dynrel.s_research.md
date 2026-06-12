# Research: sources/llvm-project/lld/test/ELF/x86-64-combined-dynrel.s

## Purpose
This lit regression test covers x86-64 ELF linking behavior for `x86-64-combined-dynrel.s`. Source comments identify the scenario: The linker script above combines the .rela.dyn and .rela.plt into a single table. ELF is clear that the DT_PLTRELSZ should match the subset of relocations that is associated with the PLT. It is less clear about what. The checked contract includes relocation or access forms such as `@GOTPCREL`, `GOT`, `GOTPC`, `PLT`.

## Important APIs/Data Structures
- assembler/source directives: `.text`, `.globl`, `.type`.
- linker and tool options: `-mc`, `--triple=x86_64-pc-linux`, `-filetype=obj`, `--shared`, `--script`, `-readobj`, `--section-headers`, `--dynamic-table`.
- relocation/symbol access forms: `@GOTPCREL`, `GOT`, `GOTPC`, `PLT`.
- ELF sections or synthetic sections referenced: `.text`.
- symbols, labels, or IR functions under test: `_start`.

## Control Flow
- Lit drives the test through: `llvm-mc --triple=x86_64-pc-linux -filetype=obj -o %t.o %s; echo "SECTIONS { \; .text : { *(.text) } \; .rela.dyn : { *(.rela.dyn) *(.rela.plt) } \; ... (7 RUN lines total)`.
- Assembly or IR execution shape is represented by labels/functions: `_start`.
- FileCheck expectation groups include `CHECK`, `CHECK-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-pc-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `echo`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.

## Risks
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.

## Test/Build Signals
- RUN lines: 7; FileCheck/expectation lines mentioning CHECK: 11.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
