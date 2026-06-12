# Research: sources/llvm-project/lld/test/ELF/dso-undef-extract-lazy.s

## Purpose
This report covers the listed LLD ELF lit assembly test for DSO undefined-symbol handling. It summarizes only this source file, including its RUN pipeline, FileCheck contracts, assembly inputs, and linker behavior under test.

## Important APIs and Data Structures
- Lit directives: 14 `RUN:` line(s); `REQUIRES` `x86`.
- Tool interfaces: `ld.lld`, `llvm-mc`, `llvm-readelf`, `llvm-ar`, `yaml2obj`, `FileCheck`, `split-file`, `rm`.
- LLD command-line surface: `-shared`.
- ELF/DWARF/relocation entities: `@function`.
- Assembly data structures: sections `.text`; symbols `_start`, `foo`, `FileHeader`, `Sections`, `DynamicSymbols`.

## Control Flow
The test flow begins with `rm -fr %t && split-file %s %t`; then `llvm-mc -filetype=obj -triple=x86_64 %t/main.s -o %t1.o`; then `llvm-mc -filetype=obj -triple=x86_64 %t/archive.s -o %t2.o`; then `rm -f %t2.a`; then `llvm-ar rc %t2.a %t2.o`. Later `RUN:` lines, when present, repeat the same fixture with alternate linker modes, object encodings, output inspections, or negative diagnostics. Embedded split-file inputs are present: `main.s`, `archive.s`, `shlib.s`, `ver.yaml`. The assembly declarations provide the symbols, sections, relocations, or script fragments that `ld.lld` consumes before LLVM inspection tools compare the output.

## Dependencies
The file depends on LLVM lit substitutions (`%s`, `%t`, `%S`) and the tools named above. Feature gating is `REQUIRES: x86`. In-file split inputs: `main.s`, `archive.s`, `shlib.s`, `ver.yaml`.

## Integration Points
This test integrates `ld.lld` command-line parsing, ELF target/writer behavior, assembler-produced object files, and LLVM read/objdump/dwarfdump checks. `FileCheck` prefixes `CHECK-FETCH` define the observable contract for this source. The report treats those prefixes as the main integration boundary because they encode the expected symbols, headers, sections, relocations, disassembly, or diagnostics.

## Risks
The main risk is drift in exact ELF layout, symbol values, relocation records, dynamic tags, or diagnostic text expected by FileCheck.

## Test and Build Signals
A passing signal is successful execution of the lit `RUN:` pipeline and exact `FileCheck` matching for `CHECK-FETCH`. The build signal is target-gated by `x86` and exercises `ld.lld`, `llvm-mc`, `llvm-readelf`, `llvm-ar`, `yaml2obj`, `split-file`, `rm`. 
