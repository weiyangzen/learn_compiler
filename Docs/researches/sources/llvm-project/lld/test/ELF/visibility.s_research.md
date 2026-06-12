# Research: sources/llvm-project/lld/test/ELF/visibility.s

## Purpose
This lit regression test covers ELF symbol versioning, visibility, and version-script diagnostics for `visibility.s`. Source comments identify the scenario: # Check the most constraining visibility attribute is propagated to the symbol tables.. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64`, `-shared`, `-readelf`.

## Important APIs/Data Structures
- assembler/source directives: `.global`, `.protected`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64`, `-shared`, `-readelf`.
- symbols, labels, or IR functions under test: `default`, `protected`, `hidden`, `internal`, `protected_with_hidden`.
- versioning structures include version definitions/requirements, version scripts, `.symver` aliases, and dynamic symbol metadata.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o; llvm-mc -filetype=obj -triple=x86_64 %p/Inputs/visibility.s -o %t2.o; ld.lld -shared %t.o %t2.o -o %t.so; llvm-readelf -s %t.so | FileCheck %s`.
- Assembly or IR execution shape is represented by labels/functions: `default`, `protected`, `hidden`, `internal`, `protected_with_hidden`.
- FileCheck expectation groups include `CHECK`, `CHECK-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`.
- external fixture inputs referenced: `%p/Inputs/visibility.s`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.

## Risks
- The main risk is changing linker layout, metadata, or diagnostics without updating the lit expectations that define this behavior.

## Test/Build Signals
- RUN lines: 4; FileCheck/expectation lines mentioning CHECK: 9.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
