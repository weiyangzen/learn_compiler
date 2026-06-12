# Research: sources/llvm-project/lld/test/ELF/user_def_init_array_start.s

## Purpose
This lit regression test covers ELF linker regression behavior for `user_def_init_array_start.s`. Source comments identify the scenario: Allow user defined __init_array_start. This is used by musl because of the the bfd linker not handling these properly. We always create them as hidden, musl should not have problems with lld.. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `-shared`.

## Important APIs/Data Structures
- assembler/source directives: `.hidden`, `.globl`, `.zero`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `-shared`.
- symbols, labels, or IR functions under test: `__init_array_start`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t.o; ld.lld %t.o -o /dev/null -shared`.
- Assembly or IR execution shape is represented by labels/functions: `__init_array_start`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-pc-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.

## Risks
- The main risk is changing linker layout, metadata, or diagnostics without updating the lit expectations that define this behavior.

## Test/Build Signals
- RUN lines: 2; FileCheck/expectation lines mentioning CHECK: 0.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: no.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
