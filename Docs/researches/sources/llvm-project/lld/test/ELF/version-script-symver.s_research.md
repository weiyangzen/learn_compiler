# Research: sources/llvm-project/lld/test/ELF/version-script-symver.s

## Purpose
This lit regression test covers ELF symbol versioning, visibility, and version-script diagnostics for `version-script-symver.s`. Source comments identify the scenario: # Test how .symver interacts with --version-script. EXACT: UND WC: UND. The checked contract includes relocation or access forms such as `R_X86_64_JUMP_SLOT`, `JUMP_SLOT`.

## Important APIs/Data Structures
- assembler/source directives: `.globl`, `.symver`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64`, `--version-script`, `-shared`, `-readelf`, `--dyn-syms`, `--check-prefix=EXACT`, `--check-prefix=WC`, `--check-prefix=MIX1`, `--check-prefix=MIX2`, `-pie`, `--export-dynamic`, `--check-prefix=EXE`, `--check-prefix=RELOC`.
- relocation/symbol access forms: `R_X86_64_JUMP_SLOT`, `JUMP_SLOT`.
- versioning structures include version definitions/requirements, version scripts, `.symver` aliases, and dynamic symbol metadata.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o; echo 'call foo3; call foo4' > %tref.s; llvm-mc -filetype=obj -triple=x86_64 %tref.s -o %tref.o; echo 'v1 { local: foo1; }; v2 { local: foo2; };' > %t1.script; ... (21 RUN lines total)`.
- FileCheck expectation groups include `EXACT`, `EXACT-NEXT`, `EXACT-NOT`, `WC`, `WC-NEXT`, `WC-NOT`, `MIX1`, `MIX1-NEXT`, `MIX1-NOT`, `MIX2`, `MIX2-NEXT`, `MIX2-NOT`, `EXE`, `RELOC`.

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
- RUN lines: 21; FileCheck/expectation lines mentioning CHECK: 0.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: yes.
- The report is based only on this source file and its embedded lit/FileCheck specification.
