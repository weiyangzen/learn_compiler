# Research: sources/llvm-project/lld/test/ELF/version-script-noundef.s

## Purpose
This lit regression test covers ELF symbol versioning, visibility, and version-script diagnostics for `version-script-noundef.s`. Source comments identify the scenario: ERR1: version script assignment of 'VERSION_1.0' to symbol 'bar' failed: symbol not defined ERR2: version script assignment of 'VERSION_1.0' to symbol 'und' failed: symbol not defined ERR3: version script assignment of 'local' to symbol 'und' failed: symbol not defined. The checked contract includes relocation or access forms such as `@PLT`, `PLT`.

## Important APIs/Data Structures
- assembler/source directives: `.text`, `.globl`, `.type`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-unknown-linux`, `--version-script`, `-shared`, `--fatal-warnings`, `-check-prefix=ERR1`, `--undefined-version`, `--no-undefined-version`, `-check-prefix=ERR2`, `-check-prefix=ERR3`.
- relocation/symbol access forms: `@PLT`, `PLT`.
- ELF sections or synthetic sections referenced: `.text`.
- symbols, labels, or IR functions under test: `foo`.
- versioning structures include version definitions/requirements, version scripts, `.symver` aliases, and dynamic symbol metadata.

## Control Flow
- Lit drives the test through: `echo "VERSION_1.0 { global: bar; };" > %t.script; llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t.o; not ld.lld --version-script %t.script -shared %t.o -o /dev/null \; --fatal-warnings 2>&1 | FileCheck -check-prefix=ERR1 %s; ... (15 RUN lines total)`.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- Assembly or IR execution shape is represented by labels/functions: `foo`.
- FileCheck expectation groups include `ERR1`, `ERR2`, `ERR3`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-unknown-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `FileCheck`, `not`, `echo`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Symbol versioning machinery: version-script parser, symbol binding/visibility, `.gnu.version*` sections, and diagnostics for duplicate or undefined versions.
- Undefined-symbol resolution policy, diagnostic rendering, suggestion logic, shared-library undefined handling, and option-controlled unresolved-symbol behavior.

## Risks
- Diagnostic wording, exit status, and stderr/stdout routing are part of the regression contract.
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.
- Version-script wildcard precedence, symbol visibility, and dynamic version table layout can change subtly when symbol resolution is refactored.
- Undefined and weak symbols intentionally differ across executable, shared, relocatable, archive, and option-controlled links.

## Test/Build Signals
- RUN lines: 15; FileCheck/expectation lines mentioning CHECK: 0.
- Negative-link coverage: yes; disassembly inspection: no; ELF/symbol metadata inspection: no.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
