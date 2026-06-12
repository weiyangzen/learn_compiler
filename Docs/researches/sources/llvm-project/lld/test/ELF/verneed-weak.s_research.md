# Research: sources/llvm-project/lld/test/ELF/verneed-weak.s

## Purpose
This lit regression test covers ELF symbol versioning, visibility, and version-script diagnostics for `verneed-weak.s`. Source comments identify the scenario: # Test that vna_flags is set to VER_FLG_WEAK if all references to a version # are weak. This allows rtld to continue with a warning instead of erroring # when the required version is not found.. The checked contract is driven by options such as `-rf`, `-file`, `-mc`, `-filetype=obj`, `-triple=x86_64`, `-gh.s`.

## Important APIs/Data Structures
- assembler/source directives: `.globl`, `.weak`, `.symver`.
- linker and tool options: `-rf`, `-file`, `-mc`, `-filetype=obj`, `-triple=x86_64`, `-gh.s`, `-gh.o`, `-shared`, `--soname=def.so`, `--version-script=ver`, `-readelf`, `-V`, `--check-prefix=WEAK1`, `--check-prefix=WEAK2`, `--check-prefix=MIXED`, `--check-prefix=STRONG`, `--as-needed`.
- symbols, labels, or IR functions under test: `f`, `g`, `h`.
- embedded split-file inputs: `ver`, `ref.s`, `refw.s`, `refw-gh.s`, `def.s`.
- versioning structures include version definitions/requirements, version scripts, `.symver` aliases, and dynamic symbol metadata.

## Control Flow
- Lit drives the test through: `rm -rf %t && split-file %s %t && cd %t; llvm-mc -filetype=obj -triple=x86_64 ref.s -o ref.o; llvm-mc -filetype=obj -triple=x86_64 refw.s -o refw.o; llvm-mc -filetype=obj -triple=x86_64 refw-gh.s -o refw-gh.o; ... (16 RUN lines total)`.
- The test materializes embedded split-file inputs before assembling, linking, or checking them.
- Assembly or IR execution shape is represented by labels/functions: `f`, `g`, `h`.
- FileCheck expectation groups include `WEAK1`, `WEAK1-NEXT`, `WEAK2`, `WEAK2-NEXT`, `MIXED`, `MIXED-NEXT`, `STRONG`, `STRONG-NEXT`, `STRONG-EMPTY`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `split-file`, `rm`, `cd`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Symbol versioning machinery: version-script parser, symbol binding/visibility, `.gnu.version*` sections, and diagnostics for duplicate or undefined versions.
- Weak-symbol resolution rules across regular objects, shared objects, archives, GOT/PLT references, and garbage collection.

## Risks
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.
- Version-script wildcard precedence, symbol visibility, and dynamic version table layout can change subtly when symbol resolution is refactored.
- Undefined and weak symbols intentionally differ across executable, shared, relocatable, archive, and option-controlled links.

## Test/Build Signals
- RUN lines: 16; FileCheck/expectation lines mentioning CHECK: 0.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
