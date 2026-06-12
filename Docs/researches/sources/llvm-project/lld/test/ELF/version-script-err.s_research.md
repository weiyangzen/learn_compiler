# Research: sources/llvm-project/lld/test/ELF/version-script-err.s

## Purpose
This lit regression test covers ELF symbol versioning, visibility, and version-script diagnostics for `version-script-err.s`. Source comments identify the scenario: ERR1: {{.*}}:1: unclosed quote ERR2: error: {{.*}}.ver:1: unexpected EOF. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `-shared`, `--version-script`, `-script-err.script`.

## Important APIs/Data Structures
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `-shared`, `--version-script`, `-script-err.script`, `-check-prefix=ERR1`, `--check-prefix=ERR2`.
- versioning structures include version definitions/requirements, version scripts, `.symver` aliases, and dynamic symbol metadata.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t.o; not ld.lld -shared %t.o -o /dev/null --version-script %p/Inputs/version-script-err.script 2>&1 | FileCheck %s; echo    "\"" > %terr1.script; not ld.lld --version-script %terr1.script -shared %t.o -o /dev/null 2>&1 | \; ... (8 RUN lines total)`.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- FileCheck expectation groups include `CHECK`, `ERR1`, `ERR2`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-pc-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `FileCheck`, `not`, `echo`.
- external fixture inputs referenced: `%p/Inputs/version-script-err.script`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Symbol versioning machinery: version-script parser, symbol binding/visibility, `.gnu.version*` sections, and diagnostics for duplicate or undefined versions.

## Risks
- Diagnostic wording, exit status, and stderr/stdout routing are part of the regression contract.
- Version-script wildcard precedence, symbol visibility, and dynamic version table layout can change subtly when symbol resolution is refactored.

## Test/Build Signals
- RUN lines: 8; FileCheck/expectation lines mentioning CHECK: 1.
- Negative-link coverage: yes; disassembly inspection: no; ELF/symbol metadata inspection: no.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
