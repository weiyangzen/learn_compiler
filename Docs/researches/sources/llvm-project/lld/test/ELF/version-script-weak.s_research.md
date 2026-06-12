# Research: sources/llvm-project/lld/test/ELF/version-script-weak.s

## Purpose
This lit regression test covers ELF symbol versioning, visibility, and version-script diagnostics for `version-script-weak.s`. Source comments identify the scenario: # An weak undefined symbol does not fetch the lazy definition. # Version scripts do not affect undefined symbols. # The version of an unfetched lazy symbol is VER_NDX_GLOBAL. It is not affected by version scripts.. The checked contract includes relocation or access forms such as `R_X86_64_JUMP_SLOT`, `@PLT`, `PLT`, `JUMP_SLOT`.

## Important APIs/Data Structures
- assembler/source directives: `.text`, `.weak`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64`, `-shared`, `--version-script`, `--start-lib`, `--end-lib`, `-readobj`, `--dyn-syms`, `-readelf`, `--check-prefix=CHECK2`, `--soname=tshared`, `--check-prefix=CHECK3`.
- relocation/symbol access forms: `R_X86_64_JUMP_SLOT`, `@PLT`, `PLT`, `JUMP_SLOT`.
- ELF sections or synthetic sections referenced: `.text`.
- versioning structures include version definitions/requirements, version scripts, `.symver` aliases, and dynamic symbol metadata.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o; echo '.globl foo; foo:' | llvm-mc -filetype=obj -triple=x86_64 - -o %t1.o; echo "{ local: *; };" > %t.script; ld.lld -shared --version-script %t.script %t.o --start-lib %t1.o --end-lib -o %t.so; ... (11 RUN lines total)`.
- FileCheck expectation groups include `CHECK`, `CHECK-NEXT`, `CHECK2`, `CHECK3`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-readobj`, `FileCheck`, `echo`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Symbol versioning machinery: version-script parser, symbol binding/visibility, `.gnu.version*` sections, and diagnostics for duplicate or undefined versions.
- Weak-symbol resolution rules across regular objects, shared objects, archives, GOT/PLT references, and garbage collection.

## Risks
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.
- Version-script wildcard precedence, symbol visibility, and dynamic version table layout can change subtly when symbol resolution is refactored.
- Undefined and weak symbols intentionally differ across executable, shared, relocatable, archive, and option-controlled links.

## Test/Build Signals
- RUN lines: 11; FileCheck/expectation lines mentioning CHECK: 16.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: yes.
- The report is based only on this source file and its embedded lit/FileCheck specification.
