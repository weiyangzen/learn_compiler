# Research: sources/llvm-project/lld/test/ELF/whole-archive-name.s

## Purpose
This lit regression test covers archive member inclusion policy for `whole-archive-name.s`. Source comments identify the scenario: There was a use after free of an archive name. Valgrind/asan would detect it.. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64-unknown-linux`, `-p`, `-f`, `-ar`.

## Important APIs/Data Structures
- assembler/source directives: `.globl`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-unknown-linux`, `-p`, `-f`, `-ar`, `-L`, `--whole-archive`, `-la`, `-Map=-`.
- symbols, labels, or IR functions under test: `_start`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t.o; mkdir -p %t.dir; rm -f %t.dir/liba.a; llvm-ar rcs %t.dir/liba.a %t.o; ... (5 RUN lines total)`.
- Assembly or IR execution shape is represented by labels/functions: `_start`.
- FileCheck expectation groups include `CHECK`, `CHECK-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-unknown-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-ar`, `FileCheck`, `rm`, `mkdir`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Archive scanning and inclusion logic for `--whole-archive`, including input-file naming and member extraction policy.

## Risks
- The main risk is changing linker layout, metadata, or diagnostics without updating the lit expectations that define this behavior.

## Test/Build Signals
- RUN lines: 5; FileCheck/expectation lines mentioning CHECK: 2.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: no.
- Shared-library link coverage: no; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
