# Research: sources/llvm-project/lld/test/ELF/version-use.s

## Purpose
This lit regression test covers ELF symbol versioning, visibility, and version-script diagnostics for `version-use.s`. The checked contract includes relocation or access forms such as `@PLT`, `PLT`.

## Important APIs/Data Structures
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `-use.so`, `-shared`, `-z`, `-readobj`.
- relocation/symbol access forms: `@PLT`, `PLT`.
- versioning structures include version definitions/requirements, version scripts, `.symver` aliases, and dynamic symbol metadata.

## Control Flow
- Lit drives the test through: `llvm-mc %s -o %t.o -filetype=obj -triple=x86_64-pc-linux; ld.lld %t.o %p/Inputs/version-use.so -o %t.so -shared -z defs; llvm-readobj -S %t.so | FileCheck %s`.
- FileCheck expectation groups include `CHECK-NOT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-pc-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- external fixture inputs referenced: `%p/Inputs/version-use.so`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Symbol versioning machinery: version-script parser, symbol binding/visibility, `.gnu.version*` sections, and diagnostics for duplicate or undefined versions.

## Risks
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.
- Version-script wildcard precedence, symbol visibility, and dynamic version table layout can change subtly when symbol resolution is refactored.

## Test/Build Signals
- RUN lines: 3; FileCheck/expectation lines mentioning CHECK: 1.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
