# Research: sources/llvm-project/lld/test/ELF/x86-64-got-plt-header.s

## Purpose
This lit regression test covers x86-64 PLT/GOT layout behavior for `x86-64-got-plt-header.s`. Source comments identify the scenario: Check that the first .got.plt entry has the address of the dynamic table.. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `-shared`, `-readobj`, `--section-data`.

## Important APIs/Data Structures
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `-shared`, `-readobj`, `--section-data`.

## Control Flow
- Lit drives the test through: `llvm-mc %s -o %t.o -filetype=obj -triple=x86_64-pc-linux; ld.lld %t.o -o %t.so -shared; llvm-readobj -S --section-data %t.so | FileCheck %s`.
- FileCheck expectation groups include `CHECK`, `CHECK-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-pc-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.

## Risks
- The main risk is changing linker layout, metadata, or diagnostics without updating the lit expectations that define this behavior.

## Test/Build Signals
- RUN lines: 3; FileCheck/expectation lines mentioning CHECK: 21.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
