# Research: sources/llvm-project/lld/test/ELF/version-script-complex-wildcards.s

## Purpose
This lit regression test covers ELF symbol versioning, visibility, and version-script diagnostics for `version-script-complex-wildcards.s`. Source comments identify the scenario: ABC: Name: _Z3abbi ABC: Name: _Z3abci@@FOO ABB: Name: _Z3abbi@@FOO. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `--version-script`, `-shared`, `-readobj`.

## Important APIs/Data Structures
- assembler/source directives: `.text`, `.globl`, `.type`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `--version-script`, `-shared`, `-readobj`, `-V`, `--check-prefix=ABC`, `--check-prefix=ABB`, `-b`, `-c`, `--check-prefix=ABBABC`, `-bc-d`, `-bd-e`, `--check-prefix=NO`, `-z`, `-za-b`, `--check-prefix=ERROR`.
- ELF sections or synthetic sections referenced: `.text`.
- symbols, labels, or IR functions under test: `_Z3abbi`, `_Z3abci`.
- versioning structures include version definitions/requirements, version scripts, `.symver` aliases, and dynamic symbol metadata.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t.o; echo "FOO { global: extern \"C++\" { ab[c]*; }; };" > %t.script; ld.lld --version-script %t.script -shared %t.o -o %t.so; llvm-readobj -V %t.so | FileCheck %s --check-prefix=ABC; ... (31 RUN lines total)`.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- Assembly or IR execution shape is represented by labels/functions: `_Z3abbi`, `_Z3abci`.
- FileCheck expectation groups include `ABC`, `ABB`, `ABBABC`, `NO`, `ERROR`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-pc-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `not`, `echo`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Symbol versioning machinery: version-script parser, symbol binding/visibility, `.gnu.version*` sections, and diagnostics for duplicate or undefined versions.

## Risks
- Diagnostic wording, exit status, and stderr/stdout routing are part of the regression contract.
- Version-script wildcard precedence, symbol visibility, and dynamic version table layout can change subtly when symbol resolution is refactored.

## Test/Build Signals
- RUN lines: 31; FileCheck/expectation lines mentioning CHECK: 0.
- Negative-link coverage: yes; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
