# Research: sources/llvm-project/lld/test/ELF/systemz-tls-gd.s

## Purpose
This lit regression test covers SystemZ TLS relocation model for `systemz-tls-gd.s`. Source comments identify the scenario: GD-REL: Relocation section '.rela.dyn' at offset {{.*}} contains 6 entries: GD-REL: 0000000000002570 0000000200000036 R_390_TLS_DTPMOD 0000000000000008 a + 0 # _GLOBAL_OFFSET_TABLE is at 0x2558. The checked contract includes relocation or access forms such as `R_390_TLS_DTPMOD`, `R_390_TLS_DTPOFF`, `R_390_TLS_TPOFF`, `@PLT`, `@TLSGD`, `TLS`.

## Important APIs/Data Structures
- assembler/source directives: `.section`, `.align`, `.quad`, `.tbss`, `.globl`, `.zero`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=s390x-unknown-linux`, `-triple=s390x`, `--crel`, `-shared`, `-soname=t1.so`, `-readelf`, `--check-prefix=GD-REL`, `-objdump`, `--no-show-raw-insn`, `--check-prefix=GD`, `--section`, `--full-contents`, `--check-prefix=GD-DATA`, `--check-prefix=NOREL`, `--check-prefix=LE`, `--check-prefix=LE-DATA`.
- relocation/symbol access forms: `R_390_TLS_DTPMOD`, `R_390_TLS_DTPOFF`, `R_390_TLS_TPOFF`, `@PLT`, `@TLSGD`, `TLS`, `GOT`, `PLT`.
- ELF sections or synthetic sections referenced: `.data.rel.ro`, `.tbss`.
- symbols, labels, or IR functions under test: `a`.
- TLS structures include `.tdata`/`.tbss`, GOT TLS slots, dynamic TLS relocations, and model-specific code sequences.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=s390x-unknown-linux %s -o %t.o; echo '.tbss; .globl b, c; b: .zero 4; c:' | llvm-mc -filetype=obj -triple=s390x --crel - -o %t1.o; ld.lld -shared -soname=t1.so %t1.o -o %t1.so; ld.lld -shared %t.o %t1.o -o %t.so; ... (15 RUN lines total)`.
- Assembly or IR execution shape is represented by labels/functions: `a`.
- FileCheck expectation groups include `GD-REL`, `GD`, `GD-DATA`, `NOREL`, `LE`, `LE-DATA`, `IE-REL`, `IE`, `IE-DATA`, `GD-REL-NEXT`, `GD-NEXT`, `GD-DATA-NEXT`, `LE-NEXT`, `LE-DATA-NEXT`, `IE-REL-NEXT`, `IE-NEXT`.

## Dependencies
- required lit features: `systemz`.
- target triples used: `s390x-unknown-linux`, `s390x`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, `echo`.

## Integration Points
- SystemZ target code in lld/ELF, including relocation expression classification, GOT/PLT entry synthesis, IFUNC handling, and TLS relaxation where applicable.
- Generic and target-specific TLS lowering: TLS segment creation, GOT/TLS entries, static TLS offsets, relocatable output, and model-specific diagnostics.

## Risks
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.
- TLS model relaxation and static TLS offset computation depend on output type, symbol preemptibility, and section ordering.

## Test/Build Signals
- RUN lines: 15; FileCheck/expectation lines mentioning CHECK: 0.
- Negative-link coverage: no; disassembly inspection: yes; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: yes.
- The report is based only on this source file and its embedded lit/FileCheck specification.
