# Research: sources/llvm-project/lld/test/ELF/version-script.s

## Purpose
This lit regression test covers ELF symbol versioning, visibility, and version-script diagnostics for `version-script.s`. Source comments identify the scenario: # `:` in `local:*` is lexed as a separate token. # Also check that both "global:" and "global :" forms are accepted ERR1: anonymous version definition is used in combination with other version definitions. The checked contract includes relocation or access forms such as `@PLT`, `PLT`.

## Important APIs/Data Structures
- assembler/source directives: `.globl`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-unknown-linux`, `-shared`, `-soname`, `--version-script`, `--fatal-warnings`, `-readelf`, `--dyn-syms`, `--check-prefix=DSO`, `-n`, `--check-prefix=DSO2`, `--check-prefix=VERDSO`, `-check-prefix=ERR1`, `-check-prefix=ERR2`, `--dynamic-list`, `-readobj`, `--hash-style=sysv`.
- relocation/symbol access forms: `@PLT`, `PLT`.
- symbols, labels, or IR functions under test: `foo1`, `foo2`, `foo3`, `_start`.
- versioning structures include version definitions/requirements, version scripts, `.symver` aliases, and dynamic symbol metadata.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %p/Inputs/shared.s -o %t2.o; ld.lld -shared %t2.o -soname shared -o %t2.so; echo "{ global: foo1; foo3; local: *; };" > %t.script; llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t.o; ... (39 RUN lines total)`.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- Assembly or IR execution shape is represented by labels/functions: `foo1`, `foo2`, `foo3`, `_start`.
- FileCheck expectation groups include `DSO`, `DSO2`, `VERDSO`, `ERR1`, `ERR2`, `DSO-NEXT`, `DSO-NOT`, `DSO2-NOT`, `VERDSO-NEXT`, `VERDSO-NOT`, `ALL`, `ALL-NEXT`, `ALL-NOT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-unknown-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-readobj`, `FileCheck`, `not`, `echo`.
- external fixture inputs referenced: `%p/Inputs/shared.s`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Symbol versioning machinery: version-script parser, symbol binding/visibility, `.gnu.version*` sections, and diagnostics for duplicate or undefined versions.

## Risks
- Diagnostic wording, exit status, and stderr/stdout routing are part of the regression contract.
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.
- Version-script wildcard precedence, symbol visibility, and dynamic version table layout can change subtly when symbol resolution is refactored.

## Test/Build Signals
- RUN lines: 39; FileCheck/expectation lines mentioning CHECK: 0.
- Negative-link coverage: yes; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
