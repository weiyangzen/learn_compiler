# Research: sources/llvm-project/lld/test/ELF/x86-64-gotpc-relax-und-dso.s

## Purpose
This lit regression test covers x86-64 relocation, relaxation, and diagnostic behavior for `x86-64-gotpc-relax-und-dso.s`. Source comments identify the scenario: RELOC: Relocations [ 0x101e + 7 - 36 = 0x1001 0x1025 + 7 - 43 = 0x1001. The checked contract includes relocation or access forms such as `R_X86_64_GLOB_DAT`, `@GOTPCREL`, `GOT`, `GOTPC`, `GLOB_DAT`.

## Important APIs/Data Structures
- assembler/source directives: `.text`, `.globl`, `.type`, `.hidden`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-unknown-linux`, `-triple=x86_64-pc-linux`, `-relax-und-dso.s`, `-shared`, `-soname=t.so`, `--hash-style=sysv`, `-readobj`, `--check-prefix=RELOC`, `-objdump`, `--no-print-imm-hex`, `--check-prefix=DISASM`.
- relocation/symbol access forms: `R_X86_64_GLOB_DAT`, `@GOTPCREL`, `GOT`, `GOTPC`, `GLOB_DAT`.
- ELF sections or synthetic sections referenced: `.text`.
- symbols, labels, or IR functions under test: `foo`, `hid`, `_start`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t.o; llvm-mc -filetype=obj -triple=x86_64-pc-linux %S/Inputs/gotpc-relax-und-dso.s -o %tdso.o; ld.lld -shared %tdso.o -soname=t.so -o %t.so; ld.lld --hash-style=sysv -shared %t.o %t.so -o %t; ... (6 RUN lines total)`.
- Assembly or IR execution shape is represented by labels/functions: `foo`, `hid`, `_start`.
- FileCheck expectation groups include `RELOC`, `DISASM`, `RELOC-NEXT`, `DISASM-EMPTY`, `DISASM-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-unknown-linux`, `x86_64-pc-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `FileCheck`.
- external fixture inputs referenced: `%S/Inputs/gotpc-relax-und-dso.s`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.

## Risks
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.

## Test/Build Signals
- RUN lines: 6; FileCheck/expectation lines mentioning CHECK: 0.
- Negative-link coverage: no; disassembly inspection: yes; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: yes.
- The report is based only on this source file and its embedded lit/FileCheck specification.
