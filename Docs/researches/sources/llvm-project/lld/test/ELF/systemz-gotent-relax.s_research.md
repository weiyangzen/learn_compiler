# Research: sources/llvm-project/lld/test/ELF/systemz-gotent-relax.s

## Purpose
This lit regression test covers SystemZ relocation and relaxation behavior for `systemz-gotent-relax.s`. Source comments identify the scenario: # Test R_390_GOTENT optimization. # --no-relax disables GOT optimization. # In our implementation, .got is retained even if all GOT-generating relocations are optimized.. The checked contract includes relocation or access forms such as `R_390_GOTENT`, `R_390_IRELATIVE`, `@GOT`, `GOT`, `IRELATIVE`, `RELATIVE`.

## Important APIs/Data Structures
- assembler/source directives: `.text`, `.globl`, `.type`, `.hidden`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=s390x-unknown-linux`, `--no-apply-dynamic-relocs`, `-readelf`, `-x`, `--check-prefixes=CHECK,NOAPPLY`, `--apply-dynamic-relocs`, `--check-prefixes=CHECK,APPLY`, `-objdump`, `--no-print-imm-hex`, `--check-prefix=DISASM`, `--no-relax`, `--check-prefix=NORELAX`.
- relocation/symbol access forms: `R_390_GOTENT`, `R_390_IRELATIVE`, `@GOT`, `GOT`, `IRELATIVE`, `RELATIVE`.
- ELF sections or synthetic sections referenced: `.text`.
- symbols, labels, or IR functions under test: `foo`, `hid`, `ifunc`, `_start`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=s390x-unknown-linux %s -o %t.o; ld.lld %t.o -o %t1 --no-apply-dynamic-relocs; llvm-readelf -S -r -x .got.plt %t1 | FileCheck --check-prefixes=CHECK,NOAPPLY %s; ld.lld %t.o -o %t1 --apply-dynamic-relocs; ... (9 RUN lines total)`.
- Assembly or IR execution shape is represented by labels/functions: `foo`, `hid`, `ifunc`, `_start`.
- FileCheck expectation groups include `CHECK`, `NOAPPLY`, `APPLY`, `DISASM`, `NORELAX`, `CHECK-NEXT`, `CHECK-LABEL`, `NOAPPLY-NEXT`, `APPLY-NEXT`, `DISASM-NEXT`, `NORELAX-LABEL`, `NORELAX-COUNT-12`.

## Dependencies
- required lit features: `systemz`.
- target triples used: `s390x-unknown-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`.

## Integration Points
- SystemZ target code in lld/ELF, including relocation expression classification, GOT/PLT entry synthesis, IFUNC handling, and TLS relaxation where applicable.

## Risks
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.

## Test/Build Signals
- RUN lines: 9; FileCheck/expectation lines mentioning CHECK: 8.
- Negative-link coverage: no; disassembly inspection: yes; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: no; relocatable-link coverage: yes.
- The report is based only on this source file and its embedded lit/FileCheck specification.
