# Research: sources/llvm-project/lld/test/ELF/version-script-reassign.s

## Purpose
This lit regression test covers ELF symbol versioning, visibility, and version-script diagnostics for `version-script-reassign.s`. Source comments identify the scenario: # Note, ld.bfd errors on these cases. # Note, ld.bfd silently accepts this case. LOCAL: warning: attempt to reassign symbol 'foo' of VER_NDX_LOCAL to version 'V1'. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64`, `-shared`, `--version-script`, `--check-prefix=LOCAL`.

## Important APIs/Data Structures
- assembler/source directives: `.globl`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64`, `-shared`, `--version-script`, `--check-prefix=LOCAL`, `-readelf`, `--dyn-syms`, `--check-prefix=LOCAL-SYM`, `--check-prefix=GLOBAL`, `--check-prefix=GLOBAL-SYM`, `--check-prefix=V1-WARN`, `--check-prefix=V1-SYM`, `--fatal-warnings`, `--undefined-version`.
- symbols, labels, or IR functions under test: `foo`.
- versioning structures include version definitions/requirements, version scripts, `.symver` aliases, and dynamic symbol metadata.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o; echo '{ global: foo; };' > %tg.ver; echo '{ local: foo; };' > %tl.ver; echo '{ global: foo; local: *; };' > %tgl.ver; ... (22 RUN lines total)`.
- Assembly or IR execution shape is represented by labels/functions: `foo`.
- FileCheck expectation groups include `LOCAL`, `LOCAL-SYM`, `GLOBAL`, `GLOBAL-SYM`, `V1-WARN`, `V1-SYM`, `LOCAL-SYM-NOT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `echo`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Symbol versioning machinery: version-script parser, symbol binding/visibility, `.gnu.version*` sections, and diagnostics for duplicate or undefined versions.

## Risks
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.
- Version-script wildcard precedence, symbol visibility, and dynamic version table layout can change subtly when symbol resolution is refactored.

## Test/Build Signals
- RUN lines: 22; FileCheck/expectation lines mentioning CHECK: 0.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
