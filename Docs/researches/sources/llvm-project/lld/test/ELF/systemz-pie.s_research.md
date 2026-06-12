# Research: sources/llvm-project/lld/test/ELF/systemz-pie.s

## Purpose
This lit regression test covers SystemZ ELF linking behavior for `systemz-pie.s`. Source comments identify the scenario: # Check -pie. # Check -nopie. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=s390x-unknown-linux`, `-pie`, `-readelf`, `--file-headers`.

## Important APIs/Data Structures
- assembler/source directives: `.globl`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=s390x-unknown-linux`, `-pie`, `-readelf`, `--file-headers`, `--program-headers`, `--dynamic`, `-no-pie`, `--check-prefix=NOPIE`.
- symbols, labels, or IR functions under test: `_start`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=s390x-unknown-linux %s -o %t1.o; ld.lld -pie %t1.o -o %t; llvm-readelf --file-headers --program-headers --dynamic %t | FileCheck %s; ld.lld -no-pie %t1.o -o %t2; ... (5 RUN lines total)`.
- Assembly or IR execution shape is represented by labels/functions: `_start`.
- FileCheck expectation groups include `CHECK`, `CHECK-NEXT`, `NOPIE`, `NOPIE-NOT`.

## Dependencies
- required lit features: `systemz`.
- target triples used: `s390x-unknown-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`.

## Integration Points
- SystemZ target code in lld/ELF, including relocation expression classification, GOT/PLT entry synthesis, IFUNC handling, and TLS relaxation where applicable.

## Risks
- The main risk is changing linker layout, metadata, or diagnostics without updating the lit expectations that define this behavior.

## Test/Build Signals
- RUN lines: 5; FileCheck/expectation lines mentioning CHECK: 21.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: no; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
