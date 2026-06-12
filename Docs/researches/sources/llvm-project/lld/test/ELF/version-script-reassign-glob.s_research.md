# Research: sources/llvm-project/lld/test/ELF/version-script-reassign-glob.s

## Purpose
This lit regression test covers ELF symbol versioning, visibility, and version-script diagnostics for `version-script-reassign-glob.s`. Source comments identify the scenario: # If both a non-* glob and a * match, non-* wins. # This is GNU linkers' behavior. We don't feel strongly this should be supported. FOO: GLOBAL DEFAULT 7 foo@@foo. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64`, `--version-script`, `-shared`, `--fatal-warnings`.

## Important APIs/Data Structures
- assembler/source directives: `.globl`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64`, `--version-script`, `-shared`, `--fatal-warnings`, `-readelf`, `--dyn-syms`, `--check-prefix=FOO`, `--check-prefix=BAR`, `--check-prefix=DUPWARN`, `--check-prefix=BAR2`.
- symbols, labels, or IR functions under test: `foo`.
- versioning structures include version definitions/requirements, version scripts, `.symver` aliases, and dynamic symbol metadata.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o; echo 'foo { foo*; }; bar { *; };' > %t.ver; ld.lld --version-script %t.ver %t.o -shared -o %t.so --fatal-warnings; llvm-readelf --dyn-syms %t.so | FileCheck --check-prefix=FOO %s; ... (11 RUN lines total)`.
- Assembly or IR execution shape is represented by labels/functions: `foo`.
- FileCheck expectation groups include `FOO`, `BAR`, `DUPWARN`, `BAR2`.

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
- RUN lines: 11; FileCheck/expectation lines mentioning CHECK: 0.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
