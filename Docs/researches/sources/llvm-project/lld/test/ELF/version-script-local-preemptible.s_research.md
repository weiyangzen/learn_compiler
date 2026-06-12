# Research: sources/llvm-project/lld/test/ELF/version-script-local-preemptible.s

## Purpose
This lit regression test covers ELF symbol versioning, visibility, and version-script diagnostics for `version-script-local-preemptible.s`. Source comments identify the scenario: # Version scripts are handled before relocation processing, so # { local: *; } does not make a canonical PLT VER_NDX_LOCAL.. The checked contract includes relocation or access forms such as `R_X86_64_JUMP_SLOT`, `PLT`, `JUMP_SLOT`.

## Important APIs/Data Structures
- assembler/source directives: `.globl`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-unknown-linux`, `-shared`, `-version-script`, `--undefined-version`, `-readelf`, `--symbols`.
- relocation/symbol access forms: `R_X86_64_JUMP_SLOT`, `PLT`, `JUMP_SLOT`.
- symbols, labels, or IR functions under test: `_start`.
- versioning structures include version definitions/requirements, version scripts, `.symver` aliases, and dynamic symbol metadata.

## Control Flow
- Lit drives the test through: `echo '.global foo; .type foo, @function; foo:' | \; llvm-mc -filetype=obj -triple=x86_64-unknown-linux - -o %t.so.o; ld.lld %t.so.o -o %t.so -shared; echo "{ global: main; local: *; };" > %t.script; ... (7 RUN lines total)`.
- Assembly or IR execution shape is represented by labels/functions: `_start`.
- FileCheck expectation groups include `CHECK`, `CHECK-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-unknown-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `echo`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Symbol versioning machinery: version-script parser, symbol binding/visibility, `.gnu.version*` sections, and diagnostics for duplicate or undefined versions.

## Risks
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.
- Version-script wildcard precedence, symbol visibility, and dynamic version table layout can change subtly when symbol resolution is refactored.

## Test/Build Signals
- RUN lines: 7; FileCheck/expectation lines mentioning CHECK: 6.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: yes.
- The report is based only on this source file and its embedded lit/FileCheck specification.
