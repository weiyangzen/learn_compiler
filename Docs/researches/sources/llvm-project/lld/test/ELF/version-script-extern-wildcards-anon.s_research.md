# Research: sources/llvm-project/lld/test/ELF/version-script-extern-wildcards-anon.s

## Purpose
This lit regression test covers ELF symbol versioning, visibility, and version-script diagnostics for `version-script-extern-wildcards-anon.s`. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `--version-script`, `-shared`, `-readobj`.

## Important APIs/Data Structures
- assembler/source directives: `.global`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `--version-script`, `-shared`, `-readobj`, `--dyn-syms`.
- symbols, labels, or IR functions under test: `_Z3bari`, `_Z3bazi`, `_Z3fooi`, `_Z3zedi`, `_ZSt3qux`.
- versioning structures include version definitions/requirements, version scripts, `.symver` aliases, and dynamic symbol metadata.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t.o; echo '{ \; global: \; _Z3bari; \; ... (13 RUN lines total)`.
- Assembly or IR execution shape is represented by labels/functions: `_Z3bari`, `_Z3bazi`, `_Z3fooi`, `_Z3zedi`, `_ZSt3qux`.
- FileCheck expectation groups include `CHECK`, `CHECK-NEXT`.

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
- RUN lines: 13; FileCheck/expectation lines mentioning CHECK: 47.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
