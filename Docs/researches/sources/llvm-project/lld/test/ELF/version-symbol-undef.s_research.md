# Research: sources/llvm-project/lld/test/ELF/version-symbol-undef.s

## Purpose
This lit regression test covers ELF symbol versioning, visibility, and version-script diagnostics for `version-symbol-undef.s`. Source comments identify the scenario: Test that each relocation points to the correct version.. The checked contract includes relocation or access forms such as `R_X86_64_64`.

## Important APIs/Data Structures
- assembler/source directives: `.global`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `--shared`, `--version-script`, `-readobj`, `--dyn-symbols`.
- relocation/symbol access forms: `R_X86_64_64`.
- versioning structures include version definitions/requirements, version scripts, `.symver` aliases, and dynamic symbol metadata.

## Control Flow
- Lit drives the test through: `echo ".data; \; .quad \"basename\"; \; .quad \"basename@FBSD_1.0\"; \; .quad \"basename@FBSD_1.1\" " > %t.s; ... (11 RUN lines total)`.
- FileCheck expectation groups include `CHECK`, `CHECK-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-pc-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `echo`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Symbol versioning machinery: version-script parser, symbol binding/visibility, `.gnu.version*` sections, and diagnostics for duplicate or undefined versions.
- Undefined-symbol resolution policy, diagnostic rendering, suggestion logic, shared-library undefined handling, and option-controlled unresolved-symbol behavior.

## Risks
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.
- Version-script wildcard precedence, symbol visibility, and dynamic version table layout can change subtly when symbol resolution is refactored.
- Undefined and weak symbols intentionally differ across executable, shared, relocatable, archive, and option-controlled links.

## Test/Build Signals
- RUN lines: 11; FileCheck/expectation lines mentioning CHECK: 35.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: yes.
- The report is based only on this source file and its embedded lit/FileCheck specification.
