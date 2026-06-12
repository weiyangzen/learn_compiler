# Research: sources/llvm-project/lld/test/ELF/whole-archive.s

## Purpose
This lit regression test covers archive member inclusion policy for `whole-archive.s`. Source comments identify the scenario: Should not add symbols from the archive by default as they are not required NOTADDED: Symbols [ NOTADDED: ]. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64-unknown-linux`, `-archive.s`, `-f`, `-ar`.

## Important APIs/Data Structures
- assembler/source directives: `.globl`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-unknown-linux`, `-archive.s`, `-f`, `-ar`, `-readobj`, `--symbols`, `--check-prefix=NOTADDED`, `--whole-archive`, `--check-prefix=ADDED`, `--no-whole-archive`, `--format=gnu`.
- symbols, labels, or IR functions under test: `_start`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t.o; llvm-mc -filetype=obj -triple=x86_64-unknown-linux \; %p/Inputs/whole-archive.s -o %ta.o; rm -f %t.a; ... (19 RUN lines total)`.
- Assembly or IR execution shape is represented by labels/functions: `_start`.
- FileCheck expectation groups include `NOTADDED`, `NOTADDED-NOT`, `ADDED`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-unknown-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-ar`, `FileCheck`, `rm`.
- external fixture inputs referenced: `%p/Inputs/whole-archive.s`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Archive scanning and inclusion logic for `--whole-archive`, including input-file naming and member extraction policy.

## Risks
- The main risk is changing linker layout, metadata, or diagnostics without updating the lit expectations that define this behavior.

## Test/Build Signals
- RUN lines: 19; FileCheck/expectation lines mentioning CHECK: 0.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: no; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
