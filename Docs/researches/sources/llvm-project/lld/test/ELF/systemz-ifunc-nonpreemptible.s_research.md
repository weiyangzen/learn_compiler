# Research: sources/llvm-project/lld/test/ELF/systemz-ifunc-nonpreemptible.s

## Purpose
This lit regression test covers SystemZ IFUNC resolution behavior for `systemz-ifunc-nonpreemptible.s`. Source comments identify the scenario: DISASM: Disassembly of section .text: DISASM: 0000000001001188 <foo>: DISASM: 000000000100118a <bar>:. The checked contract includes relocation or access forms such as `R_390_IRELATIVE`, `IRELATIVE`, `RELATIVE`.

## Important APIs/Data Structures
- assembler/source directives: `.text`, `.type`, `.globl`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=s390x-none-linux-gnu`, `-static`, `--apply-dynamic-relocs`, `-readelf`, `--section-headers`, `--relocations`, `--symbols`, `-x`, `--check-prefix=NO-APPLY-RELOC`, `--check-prefix=APPLY-RELOC`, `-objdump`, `--no-print-imm-hex`, `--no-show-raw-insn`, `--check-prefix=DISASM`.
- relocation/symbol access forms: `R_390_IRELATIVE`, `IRELATIVE`, `RELATIVE`.
- ELF sections or synthetic sections referenced: `.text`.
- symbols, labels, or IR functions under test: `foo`, `bar`, `_start`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=s390x-none-linux-gnu %s -o %t.o; ld.lld -static %t.o -o %t; ld.lld -static %t.o -o %t.apply --apply-dynamic-relocs; llvm-readelf --section-headers --relocations --symbols %t | FileCheck %s; ... (7 RUN lines total)`.
- Assembly or IR execution shape is represented by labels/functions: `foo`, `bar`, `_start`.
- FileCheck expectation groups include `NO-APPLY-RELOC`, `APPLY-RELOC`, `DISASM`, `CHECK`, `CHECK-NEXT`, `NO-APPLY-RELOC-LABEL`, `NO-APPLY-RELOC-NEXT`, `NO-APPLY-RELOC-EMPTY`, `APPLY-RELOC-LABEL`, `APPLY-RELOC-NEXT`, `APPLY-RELOC-EMPTY`, `DISASM-NEXT`.

## Dependencies
- required lit features: `systemz`.
- target triples used: `s390x-none-linux-gnu`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`.

## Integration Points
- SystemZ target code in lld/ELF, including relocation expression classification, GOT/PLT entry synthesis, IFUNC handling, and TLS relaxation where applicable.

## Risks
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.

## Test/Build Signals
- RUN lines: 7; FileCheck/expectation lines mentioning CHECK: 19.
- Negative-link coverage: no; disassembly inspection: yes; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: no; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
