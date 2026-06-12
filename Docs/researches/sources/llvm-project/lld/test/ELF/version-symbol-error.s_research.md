# Research: sources/llvm-project/lld/test/ELF/version-symbol-error.s

## Purpose
This lit regression test covers ELF symbol versioning, visibility, and version-script diagnostics for `version-symbol-error.s`. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `-shared`, `-version-script=`.

## Important APIs/Data Structures
- assembler/source directives: `.globl`, `.text`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `-shared`, `-version-script=`.
- ELF sections or synthetic sections referenced: `.text`.
- symbols, labels, or IR functions under test: `foo@V2`.
- versioning structures include version definitions/requirements, version scripts, `.symver` aliases, and dynamic symbol metadata.

## Control Flow
- Lit drives the test through: `llvm-mc %s -o %t.o -filetype=obj -triple=x86_64-pc-linux; echo "V1 {};" > %t.script; not ld.lld -shared -version-script=%t.script %t.o -o /dev/null 2>&1 \; | FileCheck %s`.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- Assembly or IR execution shape is represented by labels/functions: `foo@V2`.
- FileCheck expectation groups include `CHECK`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-pc-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `FileCheck`, `not`, `echo`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Symbol versioning machinery: version-script parser, symbol binding/visibility, `.gnu.version*` sections, and diagnostics for duplicate or undefined versions.

## Risks
- Diagnostic wording, exit status, and stderr/stdout routing are part of the regression contract.
- Version-script wildcard precedence, symbol visibility, and dynamic version table layout can change subtly when symbol resolution is refactored.

## Test/Build Signals
- RUN lines: 4; FileCheck/expectation lines mentioning CHECK: 1.
- Negative-link coverage: yes; disassembly inspection: no; ELF/symbol metadata inspection: no.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
