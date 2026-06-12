# Research: sources/llvm-project/lld/test/ELF/version-script-warn.s

## Purpose
This lit regression test covers ELF symbol versioning, visibility, and version-script diagnostics for `version-script-warn.s`. Source comments identify the scenario: # --retain-symbols-file uses the same internal infrastructure as the support # for version scripts. Do not show the warings if they both are used. MULTVER: warning: wildcard pattern '*' is used for multiple version definitions in version script. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64`, `--version-script`, `-shared`, `--check-prefix=MULTVER`.

## Important APIs/Data Structures
- assembler/source directives: `.globl`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64`, `--version-script`, `-shared`, `--check-prefix=MULTVER`, `--check-prefix=LOCGLOB`, `--fatal-warnings`, `--retain-symbols-file=`.
- symbols, labels, or IR functions under test: `foo`.
- versioning structures include version definitions/requirements, version scripts, `.symver` aliases, and dynamic symbol metadata.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o; echo 'foo { *; }; bar { *; };' > %t.ver; ld.lld --version-script %t.ver %t.o -shared -o %t.so 2>&1 | \; FileCheck --check-prefix=MULTVER %s; ... (20 RUN lines total)`.
- Assembly or IR execution shape is represented by labels/functions: `foo`.
- FileCheck expectation groups include `MULTVER`, `LOCGLOB`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64`.
- tool dependencies: `llvm-mc`, `ld.lld`, `FileCheck`, `echo`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Symbol versioning machinery: version-script parser, symbol binding/visibility, `.gnu.version*` sections, and diagnostics for duplicate or undefined versions.
- Diagnostic formatting, warning/error classification, source location reporting, and FileCheck-stable message text.

## Risks
- Version-script wildcard precedence, symbol visibility, and dynamic version table layout can change subtly when symbol resolution is refactored.
- Output ordering and path spelling are part of FileCheck expectations and can break when driver reporting changes.

## Test/Build Signals
- RUN lines: 20; FileCheck/expectation lines mentioning CHECK: 0.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: no.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
