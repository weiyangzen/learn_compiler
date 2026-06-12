# Research: sources/llvm-project/lld/test/ELF/verneed-local.s

## Purpose
This lit regression test covers ELF symbol versioning, visibility, and version-script diagnostics for `verneed-local.s`. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `-shared`, `--version-script`.

## Important APIs/Data Structures
- assembler/source directives: `.globl`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `-shared`, `--version-script`.
- symbols, labels, or IR functions under test: `_start`.
- versioning structures include version definitions/requirements, version scripts, `.symver` aliases, and dynamic symbol metadata.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %S/Inputs/verneed1.s -o %t1.o; echo "v1 {}; v2 {}; v3 { local: *; };" > %t.script; ld.lld -shared %t1.o --version-script %t.script -o %t.so; llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t.o; ... (5 RUN lines total)`.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- Assembly or IR execution shape is represented by labels/functions: `_start`.
- FileCheck expectation groups include `CHECK`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-pc-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `FileCheck`, `not`, `echo`.
- external fixture inputs referenced: `%S/Inputs/verneed1.s`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Symbol versioning machinery: version-script parser, symbol binding/visibility, `.gnu.version*` sections, and diagnostics for duplicate or undefined versions.

## Risks
- Diagnostic wording, exit status, and stderr/stdout routing are part of the regression contract.
- Version-script wildcard precedence, symbol visibility, and dynamic version table layout can change subtly when symbol resolution is refactored.

## Test/Build Signals
- RUN lines: 5; FileCheck/expectation lines mentioning CHECK: 2.
- Negative-link coverage: yes; disassembly inspection: no; ELF/symbol metadata inspection: no.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
