# Research: sources/llvm-project/lld/test/ELF/verneed-shared.s

## Purpose
This lit regression test covers ELF symbol versioning, visibility, and version-script diagnostics for `verneed-shared.s`. Source comments identify the scenario: # TRACE: {{.*}}.o: definition of f@v1 # TRACE-NEXT: {{.*}}.so: shared definition of f@v1 # Test that we can parse SHT_GNU_verneed to know that the undefined symbols in. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64`, `-shared`, `--version-script`, `-y`.

## Important APIs/Data Structures
- assembler/source directives: `.globl`, `.symver`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64`, `-shared`, `--version-script`, `-y`, `--check-prefix=TRACE`, `--implicit-check-not=f`, `-pie`, `-nm`, `-D`, `--check-prefix=NM`.
- symbols, labels, or IR functions under test: `f_v1`, `g_v2`.
- versioning structures include version definitions/requirements, version scripts, `.symver` aliases, and dynamic symbol metadata.

## Control Flow
- Lit drives the test through: `echo 'v1 { f; }; v2 { g; };' > %t.ver; llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o; ld.lld -shared --version-script %t.ver %t.o -o %t.so; ld.lld --version-script %t.ver %t.o %t.so -o /dev/null -y f@v1 | \; ... (12 RUN lines total)`.
- Assembly or IR execution shape is represented by labels/functions: `f_v1`, `g_v2`.
- FileCheck expectation groups include `TRACE`, `NM`, `CHECK`, `CHECK-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64`.
- tool dependencies: `llvm-mc`, `ld.lld`, `FileCheck`, `llvm-nm`, `echo`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Symbol versioning machinery: version-script parser, symbol binding/visibility, `.gnu.version*` sections, and diagnostics for duplicate or undefined versions.

## Risks
- Version-script wildcard precedence, symbol visibility, and dynamic version table layout can change subtly when symbol resolution is refactored.

## Test/Build Signals
- RUN lines: 12; FileCheck/expectation lines mentioning CHECK: 2.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
