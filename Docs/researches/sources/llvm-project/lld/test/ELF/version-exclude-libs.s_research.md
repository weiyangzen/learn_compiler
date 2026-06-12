# Research: sources/llvm-project/lld/test/ELF/version-exclude-libs.s

## Purpose
This lit regression test covers ELF symbol versioning, visibility, and version-script diagnostics for `version-exclude-libs.s`. Source comments identify the scenario: Test that we do not give an error message for undefined versions when the symbol is not exported to the dynamic symbol table. CHECK-ERR: symbol func@@VER2 has undefined version VER2. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `-f`, `-ar`, `--shared`.

## Important APIs/Data Structures
- assembler/source directives: `.text`, `.globl`, `.data`, `.quad`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `-f`, `-ar`, `--shared`, `--exclude-libs`, `-readobj`, `--symbols`, `--dyn-syms`, `-check-prefix`, `-DYN`, `-check-prefix=CHECK-ERR`.
- ELF sections or synthetic sections referenced: `.text`, `.data`.
- symbols, labels, or IR functions under test: `_start`.
- versioning structures include version definitions/requirements, version scripts, `.symver` aliases, and dynamic symbol metadata.

## Control Flow
- Lit drives the test through: `llvm-mc %p/Inputs/versiondef.s -o %t.o -filetype=obj -triple=x86_64-pc-linux; rm -f %t.a; llvm-ar -r %t.a %t.o; llvm-mc %s -o %t2.o -filetype=obj -triple=x86_64-pc-linux; ... (8 RUN lines total)`.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- Assembly or IR execution shape is represented by labels/functions: `_start`.
- FileCheck expectation groups include `CHECK`, `CHECK-NEXT`, `CHECK-DYN-NOT`, `CHECK-ERR`, `CHECK-ERR-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-pc-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-ar`, `FileCheck`, `not`, `rm`.
- external fixture inputs referenced: `%p/Inputs/versiondef.s`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Symbol versioning machinery: version-script parser, symbol binding/visibility, `.gnu.version*` sections, and diagnostics for duplicate or undefined versions.

## Risks
- Diagnostic wording, exit status, and stderr/stdout routing are part of the regression contract.
- Version-script wildcard precedence, symbol visibility, and dynamic version table layout can change subtly when symbol resolution is refactored.

## Test/Build Signals
- RUN lines: 8; FileCheck/expectation lines mentioning CHECK: 7.
- Negative-link coverage: yes; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: yes.
- The report is based only on this source file and its embedded lit/FileCheck specification.
