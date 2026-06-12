# Research: sources/llvm-project/lld/test/ELF/version-script-symver-extern.s

## Purpose
This lit regression test covers ELF symbol versioning, visibility, and version-script diagnostics for `version-script-symver-extern.s`. Source comments identify the scenario: EXACT: UND MIX1: UND MIX2: UND. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64`, `--version-script`, `-shared`, `-readelf`.

## Important APIs/Data Structures
- assembler/source directives: `.globl`, `.symver`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64`, `--version-script`, `-shared`, `-readelf`, `--dyn-syms`, `--check-prefix=EXACT`, `--check-prefix=MIX1`, `--check-prefix=MIX2`, `--check-prefix=MIX3`.
- versioning structures include version definitions/requirements, version scripts, `.symver` aliases, and dynamic symbol metadata.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o; echo 'v1 { local: extern "C++" { "foo1()"; "foo3(int)"; }; }; v2 { local: extern "C++" { "foo2()"; "foo4(int)"; }; };' > %t1.script; ld.lld --version-script %t1.script -shared %t.o -o %t1.so; llvm-readelf --dyn-syms %t1.so | FileCheck --check-prefix=EXACT %s; ... (13 RUN lines total)`.
- FileCheck expectation groups include `EXACT`, `EXACT-NEXT`, `EXACT-NOT`, `MIX1`, `MIX1-NEXT`, `MIX1-NOT`, `MIX2`, `MIX2-NEXT`, `MIX2-NOT`, `MIX3`, `MIX3-NEXT`, `MIX3-NOT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `echo`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Symbol versioning machinery: version-script parser, symbol binding/visibility, `.gnu.version*` sections, and diagnostics for duplicate or undefined versions.

## Risks
- Version-script wildcard precedence, symbol visibility, and dynamic version table layout can change subtly when symbol resolution is refactored.

## Test/Build Signals
- RUN lines: 13; FileCheck/expectation lines mentioning CHECK: 0.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
