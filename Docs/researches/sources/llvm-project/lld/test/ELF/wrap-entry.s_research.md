# Research: sources/llvm-project/lld/test/ELF/wrap-entry.s

## Purpose
This lit regression test covers linker --wrap symbol interposition behavior for `wrap-entry.s`. Source comments identify the scenario: / Note, ld.bfd uses _start as the _entry.. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `-wrap=_start`, `-readobj`, `--symbols`.

## Important APIs/Data Structures
- assembler/source directives: `.global`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `-wrap=_start`, `-readobj`, `--symbols`, `-h`.
- symbols, labels, or IR functions under test: `_start`, `__wrap__start`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t.o; ld.lld -o %t.exe %t.o -wrap=_start; llvm-readobj --symbols -h %t.exe | FileCheck %s`.
- Assembly or IR execution shape is represented by labels/functions: `_start`, `__wrap__start`.
- FileCheck expectation groups include `CHECK`, `CHECK-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-pc-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- `--wrap` rewriting in symbol resolution, archive extraction, PLT/GOT references, entry handling, and shared-library interactions.

## Risks
- `--wrap` affects both undefined references and archive extraction, so regressions can appear as either wrong symbols or missing members.

## Test/Build Signals
- RUN lines: 3; FileCheck/expectation lines mentioning CHECK: 3.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: no; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
