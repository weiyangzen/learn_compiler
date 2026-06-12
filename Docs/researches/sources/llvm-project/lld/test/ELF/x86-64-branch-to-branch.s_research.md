# Research: sources/llvm-project/lld/test/ELF/x86-64-branch-to-branch.s

## Purpose
This lit regression test covers x86-64 ELF linking behavior for `x86-64-branch-to-branch.s`. Source comments identify the scenario: # Test that the branch-to-branch optimization follows the links # from f1 -> f2 -> f3 and updates all references to point to f3. # Test that branch-to-branch is disabled by default.. The checked contract includes relocation or access forms such as `R_X86_64_PLT32`, `@PLT`, `PLT`.

## Important APIs/Data Structures
- assembler/source directives: `.section`, `.globl`, `.type`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `--branch-to-branch`, `--emit-relocs`, `-objdump`, `--check-prefixes=CHECK,B2B`, `--check-prefixes=RELOC,B2B-RELOC`, `-O2`, `--check-prefixes=CHECK,NOB2B`, `--check-prefixes=RELOC,NOB2B-RELOC`, `--no-branch-to-branch`, `-shared`.
- relocation/symbol access forms: `R_X86_64_PLT32`, `@PLT`, `PLT`.
- ELF sections or synthetic sections referenced: `.rodata.vtable`, `.text._start`, `.text.f1`, `.text.f2`, `.text.f3`, `.text.f4`, `.text.f5`, `.rodata.f6`, `.wtext.f7`.
- symbols, labels, or IR functions under test: `vtable`, `_start`, `f1`, `f2`, `f3`, `f4`, `f5`, `f6`, `f7`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t.o; ld.lld %t.o -o %t --branch-to-branch --emit-relocs; llvm-objdump -d -s %t | FileCheck --check-prefixes=CHECK,B2B %s; llvm-objdump -r %t | FileCheck --check-prefixes=RELOC,B2B-RELOC %s; ... (16 RUN lines total)`.
- Assembly or IR execution shape is represented by labels/functions: `vtable`, `_start`, `f1`, `f2`, `f3`, `f4`, `f5`, `f6`, `f7`.
- FileCheck expectation groups include `CHECK`, `B2B`, `RELOC`, `B2B-RELOC`, `NOB2B`, `NOB2B-RELOC`, `RELOC-NEXT`, `B2B-NEXT`, `B2B-RELOC-NEXT`, `NOB2B-RELOC-NEXT`, `B2B-SAME`, `NOB2B-NEXT`, `CHECK-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-pc-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.

## Risks
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.

## Test/Build Signals
- RUN lines: 16; FileCheck/expectation lines mentioning CHECK: 4.
- Negative-link coverage: no; disassembly inspection: yes; ELF/symbol metadata inspection: no.
- Shared-library link coverage: yes; relocatable-link coverage: yes.
- The report is based only on this source file and its embedded lit/FileCheck specification.
