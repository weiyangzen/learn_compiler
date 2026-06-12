# Research: sources/llvm-project/lld/test/ELF/systemz-reloc-abs.s

## Purpose
This lit regression test covers SystemZ relocation and relaxation behavior for `systemz-reloc-abs.s`. Source comments identify the scenario: OVERFLOW1: relocation R_390_8 out of range: -129 is not in [-128, 255] OVERFLOW1: relocation R_390_16 out of range: -32769 is not in [-32768, 65535] OVERFLOW1: relocation R_390_32 out of range: -2147483649 is not in [-2147483648, 4294967295]. The checked contract includes relocation or access forms such as `R_390_8`, `R_390_16`, `R_390_32`.

## Important APIs/Data Structures
- assembler/source directives: `.globl`, `.data`, `.byte`, `.word`, `.long`, `.quad`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=s390x`, `-readelf`, `-x`, `--check-prefix=OVERFLOW1`, `--check-prefix=OVERFLOW2`.
- relocation/symbol access forms: `R_390_8`, `R_390_16`, `R_390_32`.
- ELF sections or synthetic sections referenced: `.data`.
- symbols, labels, or IR functions under test: `_start`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=s390x %s -o %t.o; llvm-mc -filetype=obj -triple=s390x %S/Inputs/abs255.s -o %t255.o; llvm-mc -filetype=obj -triple=s390x %S/Inputs/abs256.s -o %t256.o; llvm-mc -filetype=obj -triple=s390x %S/Inputs/abs257.s -o %t257.o; ... (8 RUN lines total)`.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- Assembly or IR execution shape is represented by labels/functions: `_start`.
- FileCheck expectation groups include `CHECK`, `CHECK-NEXT`, `OVERFLOW1`, `OVERFLOW2`.

## Dependencies
- required lit features: `systemz`.
- target triples used: `s390x`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `not`.
- external fixture inputs referenced: `%S/Inputs/abs255.s`, `%S/Inputs/abs256.s`, `%S/Inputs/abs257.s`.

## Integration Points
- SystemZ target code in lld/ELF, including relocation expression classification, GOT/PLT entry synthesis, IFUNC handling, and TLS relaxation where applicable.

## Risks
- Diagnostic wording, exit status, and stderr/stdout routing are part of the regression contract.
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.

## Test/Build Signals
- RUN lines: 8; FileCheck/expectation lines mentioning CHECK: 2.
- Negative-link coverage: yes; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: no; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
