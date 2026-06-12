# Research: sources/llvm-project/lld/test/ELF/version-script-locals-extern.s

## Purpose
This lit regression test covers ELF symbol versioning, visibility, and version-script diagnostics for `version-script-locals-extern.s`. Source comments identify the scenario: ABB: VersionSymbols [ ABC: VersionSymbols [. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `--version-script`, `-shared`, `-readobj`.

## Important APIs/Data Structures
- assembler/source directives: `.globl`, `.type`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `--version-script`, `-shared`, `-readobj`, `-V`, `--check-prefix=ABB`, `--check-prefix=ABC`.
- symbols, labels, or IR functions under test: `_Z3abbi`, `_Z3abci`.
- versioning structures include version definitions/requirements, version scripts, `.symver` aliases, and dynamic symbol metadata.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t.o; echo "FOO { local: extern \"C++\" { \"abb(int)\"; }; };" > %t.script; ld.lld --version-script %t.script -shared %t.o -o %t.so; llvm-readobj -V %t.so | FileCheck %s --check-prefix=ABB; ... (11 RUN lines total)`.
- Assembly or IR execution shape is represented by labels/functions: `_Z3abbi`, `_Z3abci`.
- FileCheck expectation groups include `ABB`, `ABB-NEXT`, `ABC`, `ABC-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-pc-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `echo`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Symbol versioning machinery: version-script parser, symbol binding/visibility, `.gnu.version*` sections, and diagnostics for duplicate or undefined versions.

## Risks
- Version-script wildcard precedence, symbol visibility, and dynamic version table layout can change subtly when symbol resolution is refactored.

## Test/Build Signals
- RUN lines: 11; FileCheck/expectation lines mentioning CHECK: 0.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
