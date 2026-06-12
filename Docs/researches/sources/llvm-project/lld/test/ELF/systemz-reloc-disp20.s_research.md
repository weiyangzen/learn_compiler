# Research: sources/llvm-project/lld/test/ELF/systemz-reloc-disp20.s

## Purpose
This lit regression test covers SystemZ relocation and relaxation behavior for `systemz-reloc-disp20.s`. Source comments identify the scenario: RANGE: relocation R_390_20 out of range: 524288 is not in [-524288, 524287] DUMP: 0x00000000 [[INSN]]. The checked contract includes relocation or access forms such as `R_390_20`.

## Important APIs/Data Structures
- assembler/source directives: `.text`, `.globl`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=s390x`, `-defsym`, `--image-base=0`, `-Ttext=0`, `--check-prefix`, `-readelf`, `--hex-dump=.text`, `-DINSN=`.
- relocation/symbol access forms: `R_390_20`.
- ELF sections or synthetic sections referenced: `.text`.
- symbols, labels, or IR functions under test: `_start`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=s390x -defsym DISP=74565 %s -o %t1.o; llvm-mc -filetype=obj -triple=s390x -defsym DISP=524287 %s -o %t2.o; llvm-mc -filetype=obj -triple=s390x -defsym DISP=524288 %s -o %t3.o; ld.lld --image-base=0 -Ttext=0 %t1.o -o %t1out; ... (8 RUN lines total)`.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- Assembly or IR execution shape is represented by labels/functions: `_start`.
- FileCheck expectation groups include `RANGE`, `DUMP`.

## Dependencies
- required lit features: `systemz`.
- target triples used: `s390x`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `not`.

## Integration Points
- SystemZ target code in lld/ELF, including relocation expression classification, GOT/PLT entry synthesis, IFUNC handling, and TLS relaxation where applicable.

## Risks
- Diagnostic wording, exit status, and stderr/stdout routing are part of the regression contract.
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.

## Test/Build Signals
- RUN lines: 8; FileCheck/expectation lines mentioning CHECK: 0.
- Negative-link coverage: yes; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: no; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
