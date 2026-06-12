# Research: sources/llvm-project/lld/test/ELF/systemz-reloc-pcdbl.s

## Purpose
This lit regression test covers SystemZ relocation and relaxation behavior for `systemz-reloc-pcdbl.s`. Source comments identify the scenario: LIMITS: je 0x101111e LIMITS: jge 0x101001126 LIMITS: bprp 5, 0x1002132, 0x1001134. The checked contract includes relocation or access forms such as `R_390_PC16DBL`, `R_390_PC32DBL`, `R_390_PC12DBL`, `R_390_PC24DBL`, `PC32`, `PC16`.

## Important APIs/Data Structures
- assembler/source directives: `.global`.
- linker and tool options: `-mc`, `--filetype=obj`, `--triple=s390x-unknown-linux`, `-mcpu=z13`, `--defsym`, `-objdump`, `--no-show-raw-insn`, `--mcpu=z13`, `--check-prefix=CHECK`, `-0x10000`, `-0x100000000`, `-0x1000`, `-0x1000000`, `--check-prefix=LIMITS`, `-0x10002`, `-0x100000002`, `-0x1002`, `-0x1000002`.
- relocation/symbol access forms: `R_390_PC16DBL`, `R_390_PC32DBL`, `R_390_PC12DBL`, `R_390_PC24DBL`, `PC32`, `PC16`.
- symbols, labels, or IR functions under test: `_start`, `pc16dbl`, `pc32dbl`, `pc12dbl`, `pc24dbl`.

## Control Flow
- Lit drives the test through: `llvm-mc --filetype=obj --triple=s390x-unknown-linux -mcpu=z13 %s -o %t.o; ld.lld %t.o --defsym foo16=pc16dbl+4 --defsym bar16=pc16dbl --defsym foo32=pc32dbl+6 --defsym bar32=pc32dbl --defsym foo12=pc12dbl+6 --defsym bar12=pc12dbl --defsym foo24=pc24dbl+6 --defsym bar24=pc24dbl -o %t; llvm-objdump --no-show-raw-insn --mcpu=z13 -d %t | FileCheck %s --check-prefix=CHECK; ld.lld %t.o --defsym foo16=pc16dbl+0xfffe --defsym bar16=pc16dbl+4-0x10000 --defsym foo32=pc32dbl+0xfffffffe --defsym bar32=pc32dbl+6-0x100000000 --defsym foo12=pc12dbl+0xffe --defsym bar12=pc12dbl+6-0x1000 --defsym foo24=pc24dbl+0xfffffe --defsym bar24=pc24dbl+6-0x1000000 -o %t.limits; ... (7 RUN lines total)`.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- Assembly or IR execution shape is represented by labels/functions: `_start`, `pc16dbl`, `pc32dbl`, `pc12dbl`, `pc24dbl`.
- FileCheck expectation groups include `CHECK`, `LIMITS`, `LIMITS-NEXT`, `ERROR-RANGE`, `ERROR-ALIGN`, `ERROR-ALIGN-NEXT`.

## Dependencies
- required lit features: `systemz`.
- target triples used: `s390x-unknown-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`.

## Integration Points
- SystemZ target code in lld/ELF, including relocation expression classification, GOT/PLT entry synthesis, IFUNC handling, and TLS relaxation where applicable.

## Risks
- Diagnostic wording, exit status, and stderr/stdout routing are part of the regression contract.
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.

## Test/Build Signals
- RUN lines: 7; FileCheck/expectation lines mentioning CHECK: 12.
- Negative-link coverage: yes; disassembly inspection: yes; ELF/symbol metadata inspection: no.
- Shared-library link coverage: no; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
