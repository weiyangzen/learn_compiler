# Research: sources/llvm-project/lld/test/ELF/x86-64-rela.s

## Purpose
This lit regression test covers x86-64 ELF linking behavior for `x86-64-rela.s`. The checked contract includes relocation or access forms such as `PLT`.

## Important APIs/Data Structures
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `-shared`, `-readobj`, `--dynamic-table`, `-triple=x86_64-pc-linux-gnux32`.
- relocation/symbol access forms: `PLT`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t.o; ld.lld %t.o -o %t.so -shared; llvm-readobj --dynamic-table %t.so | FileCheck %s; llvm-mc -filetype=obj -triple=x86_64-pc-linux-gnux32 %s -o %t.o; ... (6 RUN lines total)`.
- FileCheck expectation groups include `CHECK`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-pc-linux`, `x86_64-pc-linux-gnux32`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.

## Risks
- The main risk is changing linker layout, metadata, or diagnostics without updating the lit expectations that define this behavior.

## Test/Build Signals
- RUN lines: 6; FileCheck/expectation lines mentioning CHECK: 1.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
