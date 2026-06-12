# Research: sources/llvm-project/lld/test/ELF/systemz-reloc-got.s

## Purpose
This lit regression test covers SystemZ relocation and relaxation behavior for `systemz-reloc-got.s`. Source comments identify the scenario: # Note: Without norelro the distance between .got and .got.plt causes # R_390_GOTPLT12 relocations to always overflow. # Note: _GLOBAL_OFFSET_TABLE is at .got. The checked contract includes relocation or access forms such as `R_390_GOTPLT12`, `R_390_GOTENT`, `R_390_GOTPLTENT`, `R_390_GOT12`, `R_390_GOT20`, `R_390_GOTPLT20`.

## Important APIs/Data Structures
- assembler/source directives: `.text`, `.data`, `.space`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=s390x-unknown-linux`, `-z`, `-shared`, `-soname=t.so`, `-readelf`, `-x`, `-objdump`, `--no-show-raw-insn`, `--check-prefix=DISASM`.
- relocation/symbol access forms: `R_390_GOTPLT12`, `R_390_GOTENT`, `R_390_GOTPLTENT`, `R_390_GOT12`, `R_390_GOT20`, `R_390_GOTPLT20`, `R_390_GOT16`, `R_390_GOTPLT16`, `R_390_GOT32`, `R_390_GOTPLT32`, `R_390_GOT64`, `R_390_GOTPLT64`, `GOT`, `PLT`.
- ELF sections or synthetic sections referenced: `.text`, `.data`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=s390x-unknown-linux %s -o %t.o; ld.lld -z norelro -shared %t.o -soname=t.so -o %t.so; llvm-readelf -S -x .data %t.so | FileCheck %s; llvm-objdump -d --no-show-raw-insn %t.so | FileCheck %s --check-prefix=DISASM`.
- FileCheck expectation groups include `DISASM`, `CHECK`, `DISASM-NEXT`, `CHECK-NEXT`.

## Dependencies
- required lit features: `systemz`.
- target triples used: `s390x-unknown-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`.

## Integration Points
- SystemZ target code in lld/ELF, including relocation expression classification, GOT/PLT entry synthesis, IFUNC handling, and TLS relaxation where applicable.

## Risks
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.

## Test/Build Signals
- RUN lines: 4; FileCheck/expectation lines mentioning CHECK: 8.
- Negative-link coverage: no; disassembly inspection: yes; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
