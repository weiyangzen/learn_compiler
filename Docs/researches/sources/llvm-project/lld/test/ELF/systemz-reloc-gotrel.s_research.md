# Research: sources/llvm-project/lld/test/ELF/systemz-reloc-gotrel.s

## Purpose
This lit regression test covers SystemZ relocation and relaxation behavior for `systemz-reloc-gotrel.s`. Source comments identify the scenario: # .data holds relocations against non-preemptible symbols (link-time # constants): GOTOFF (bar) and PLTOFF (baz). For PLTOFF (baz) the scan # rewrites R_PLT_GOTREL → R_GOTREL via fromPlt so the result is. The checked contract includes relocation or access forms such as `R_390_GOTOFF16`, `R_390_PLTOFF16`, `R_390_GOTOFF`, `R_390_PLTOFF32`, `R_390_GOTOFF64`, `R_390_PLTOFF64`.

## Important APIs/Data Structures
- assembler/source directives: `.hidden`, `.globl`, `.data`, `.space`, `.section`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=s390x-unknown-linux`, `-shared`, `-soname=t.so`, `-readelf`, `-x`.
- relocation/symbol access forms: `R_390_GOTOFF16`, `R_390_PLTOFF16`, `R_390_GOTOFF`, `R_390_PLTOFF32`, `R_390_GOTOFF64`, `R_390_PLTOFF64`, `GOT`, `GOTOFF`, `PLT`.
- ELF sections or synthetic sections referenced: `.data`, `.data1`.
- symbols, labels, or IR functions under test: `bar`, `baz`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=s390x-unknown-linux %s -o %t.o; ld.lld -shared %t.o -soname=t.so -o %t.so; llvm-readelf -S -s -x .data -x .data1 %t.so | FileCheck %s`.
- Assembly or IR execution shape is represented by labels/functions: `bar`, `baz`.
- FileCheck expectation groups include `CHECK`, `CHECK-NEXT`.

## Dependencies
- required lit features: `systemz`.
- target triples used: `s390x-unknown-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`.

## Integration Points
- SystemZ target code in lld/ELF, including relocation expression classification, GOT/PLT entry synthesis, IFUNC handling, and TLS relaxation where applicable.

## Risks
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.

## Test/Build Signals
- RUN lines: 3; FileCheck/expectation lines mentioning CHECK: 11.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
