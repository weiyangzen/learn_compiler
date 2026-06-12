# Research: sources/llvm-project/lld/test/ELF/verdef-defaultver.s

## Purpose
This lit regression test covers ELF symbol versioning, visibility, and version-script diagnostics for `verdef-defaultver.s`. Source comments identify the scenario: DSO: DynamicSymbols [ # Check that we can link against DSO produced. EXE: DynamicSymbols [. The checked contract is driven by options such as `-rf`, `-file`, `-mc`, `-filetype=obj`, `-triple=x86_64-unknown-linux`, `-defaultver.s`.

## Important APIs/Data Structures
- assembler/source directives: `.globl`, `.long`.
- linker and tool options: `-rf`, `-file`, `-mc`, `-filetype=obj`, `-triple=x86_64-unknown-linux`, `-defaultver.s`, `--hash-style=sysv`, `-shared`, `-soname`, `--version-script`, `--undefined-version`, `-readobj`, `-V`, `--dyn-syms`, `--check-prefix=DSO`, `-triple=x86_64`, `--check-prefix=EXE`, `--version-script=`.
- symbols, labels, or IR functions under test: `_start`, `a`, `c`.
- embedded split-file inputs: `a.s`, `b.s`.
- versioning structures include version definitions/requirements, version scripts, `.symver` aliases, and dynamic symbol metadata.

## Control Flow
- Lit drives the test through: `rm -rf %t && split-file %s %t && cd %t; llvm-mc -filetype=obj -triple=x86_64-unknown-linux %p/Inputs/verdef-defaultver.s -o %t1; echo "V1 { global: a; b; local: *; };" > %t.script; echo "V2 { global: b; c; } V1;" >> %t.script; ... (14 RUN lines total)`.
- The test materializes embedded split-file inputs before assembling, linking, or checking them.
- Assembly or IR execution shape is represented by labels/functions: `_start`, `a`, `c`.
- FileCheck expectation groups include `DSO`, `DSO-NEXT`, `EXE`, `EXE-NEXT`, `PREEMPT`, `PREEMPT-DAG`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-unknown-linux`, `x86_64`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-readobj`, `FileCheck`, `split-file`, `rm`, `cd`, `echo`.
- external fixture inputs referenced: `%p/Inputs/verdef-defaultver.s`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Symbol versioning machinery: version-script parser, symbol binding/visibility, `.gnu.version*` sections, and diagnostics for duplicate or undefined versions.

## Risks
- Version-script wildcard precedence, symbol visibility, and dynamic version table layout can change subtly when symbol resolution is refactored.

## Test/Build Signals
- RUN lines: 14; FileCheck/expectation lines mentioning CHECK: 0.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
