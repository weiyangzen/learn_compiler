# Research: sources/llvm-project/lld/test/ELF/systemz-reloc-pc32.s

## Purpose
This lit regression test covers SystemZ relocation and relaxation behavior for `systemz-reloc-pc32.s`. Source comments identify the scenario: # Check recompile with -fPIC error message # Check patching of negative addends RANGE: error: [[FILE]]:(.text+0x0): relocation R_390_PC32 out of range. The checked contract includes relocation or access forms such as `R_390_PC32`, `PC32`.

## Important APIs/Data Structures
- assembler/source directives: `.data`, `.byte`, `.long`, `.text`, `.globl`, `.space`.
- linker and tool options: `-rf`, `-file`, `-mc`, `-filetype=obj`, `-triple=s390x-unknown-linux`, `-shared`, `-triple=s390x`, `-defsym`, `--image-base=0`, `-Ttext=0`, `-DFILE=`, `--check-prefix`, `-readelf`, `--hex-dump=.text`, `-DADDEND=ffffffff`, `-DADDEND=80000000`.
- relocation/symbol access forms: `R_390_PC32`, `PC32`.
- ELF sections or synthetic sections referenced: `.data`, `.text`.
- symbols, labels, or IR functions under test: `_start`.
- embedded split-file inputs: `shared.s`, `addend.s`.

## Control Flow
- Lit drives the test through: `rm -rf %t && split-file %s %t; llvm-mc -filetype=obj -triple=s390x-unknown-linux %t/shared.s -o %t/shared.o; not ld.lld -shared %t/shared.o -o /dev/null 2>&1 | FileCheck %s; llvm-mc -filetype=obj -triple=s390x -defsym ADDEND=1 %t/addend.s -o %t/1.o; ... (11 RUN lines total)`.
- The test materializes embedded split-file inputs before assembling, linking, or checking them.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- Assembly or IR execution shape is represented by labels/functions: `_start`.
- FileCheck expectation groups include `CHECK`, `RANGE`, `DUMP`.

## Dependencies
- required lit features: `systemz`.
- target triples used: `s390x-unknown-linux`, `s390x`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `not`, `split-file`, `rm`.

## Integration Points
- SystemZ target code in lld/ELF, including relocation expression classification, GOT/PLT entry synthesis, IFUNC handling, and TLS relaxation where applicable.

## Risks
- Diagnostic wording, exit status, and stderr/stdout routing are part of the regression contract.
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.

## Test/Build Signals
- RUN lines: 11; FileCheck/expectation lines mentioning CHECK: 3.
- Negative-link coverage: yes; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
