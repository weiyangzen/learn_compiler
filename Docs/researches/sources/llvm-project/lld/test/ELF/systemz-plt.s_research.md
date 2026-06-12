# Research: sources/llvm-project/lld/test/ELF/systemz-plt.s

## Purpose
This lit regression test covers SystemZ PLT/GOT generation behavior for `systemz-plt.s`. Source comments identify the scenario: # A canonical PLT has a non-zero st_value. bar and weak are called but their # addresses are not taken, so a canonical PLT is not necessary. # The .got.plt slots relocated by .rela.plt point to .plt. The checked contract includes relocation or access forms such as `R_390_JMP_SLOT`, `PLT`.

## Important APIs/Data Structures
- assembler/source directives: `.global`, `.weak`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=s390x-unknown-linux`, `-shared`, `-soname=t1.so`, `--crel`, `-z`, `-code`, `-readelf`, `-x`, `-objdump`, `--check-prefixes=DIS`.
- relocation/symbol access forms: `R_390_JMP_SLOT`, `PLT`.
- symbols, labels, or IR functions under test: `_start`, `foo`.

## Control Flow
- Lit drives the test through: `echo '.globl bar, weak; .type bar,@function; .type weak,@function; bar: weak:' > %t1.s; llvm-mc -filetype=obj -triple=s390x-unknown-linux %t1.s -o %t1.o; ld.lld -shared %t1.o -soname=t1.so -o %t1.so; llvm-mc -filetype=obj -triple=s390x-unknown-linux --crel %s -o %t.o; ... (7 RUN lines total)`.
- Assembly or IR execution shape is represented by labels/functions: `_start`, `foo`.
- FileCheck expectation groups include `DIS`, `CHECK`, `CHECK-NEXT`, `DIS-NEXT`.

## Dependencies
- required lit features: `systemz`.
- target triples used: `s390x-unknown-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, `echo`.

## Integration Points
- SystemZ target code in lld/ELF, including relocation expression classification, GOT/PLT entry synthesis, IFUNC handling, and TLS relaxation where applicable.

## Risks
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.

## Test/Build Signals
- RUN lines: 7; FileCheck/expectation lines mentioning CHECK: 14.
- Negative-link coverage: no; disassembly inspection: yes; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: yes.
- The report is based only on this source file and its embedded lit/FileCheck specification.
