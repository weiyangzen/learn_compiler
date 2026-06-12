# Research: sources/llvm-project/lld/test/ELF/verdef-dependency.s

## Purpose
This lit regression test covers ELF symbol versioning, visibility, and version-script diagnostics for `verdef-dependency.s`. Source comments identify the scenario: DSO: VersionDefinitions [. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64-unknown-linux`, `--version-script`, `--undefined-version`, `-shared`.

## Important APIs/Data Structures
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-unknown-linux`, `--version-script`, `--undefined-version`, `-shared`, `-soname`, `-readobj`, `-V`, `--dyn-syms`, `--check-prefix=DSO`.
- versioning structures include version definitions/requirements, version scripts, `.symver` aliases, and dynamic symbol metadata.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t.o; echo "LIBSAMPLE_1.0 { global: a; local: *; };" > %t.script; echo "LIBSAMPLE_2.0 { global: b; local: *; } LIBSAMPLE_1.0;" >> %t.script; echo "LIBSAMPLE_3.0 { global: c; } LIBSAMPLE_2.0;" >> %t.script; ... (6 RUN lines total)`.
- FileCheck expectation groups include `DSO`, `DSO-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-unknown-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `echo`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Symbol versioning machinery: version-script parser, symbol binding/visibility, `.gnu.version*` sections, and diagnostics for duplicate or undefined versions.

## Risks
- Version-script wildcard precedence, symbol visibility, and dynamic version table layout can change subtly when symbol resolution is refactored.

## Test/Build Signals
- RUN lines: 6; FileCheck/expectation lines mentioning CHECK: 0.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
