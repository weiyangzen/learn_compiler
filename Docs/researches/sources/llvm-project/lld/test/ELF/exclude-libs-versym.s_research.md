# Research: sources/llvm-project/lld/test/ELF/exclude-libs-versym.s

## Purpose
This report covers the listed LLD ELF lit assembly test for --exclude-libs and symbol exclusion. It summarizes only this source file, including its RUN pipeline, FileCheck contracts, assembly inputs, and linker behavior under test.

## Important APIs and Data Structures
- Lit directives: 8 `RUN:` line(s); `REQUIRES` `x86`.
- Tool interfaces: `ld.lld`, `llvm-mc`, `llvm-readelf`, `llvm-ar`, `FileCheck`, `split-file`, `rm`.
- LLD command-line surface: `-shared`, `--version-script`, `--exclude-libs`.
- ELF/DWARF/relocation entities: `@v2`.
- Assembly data structures: sections none observed; symbols `_start`, `foo`, `bar_v1`.

## Control Flow
The test flow begins with `rm -rf %t && split-file %s %t`; then `llvm-mc -filetype=obj -triple=x86_64 %t/a.s -o %t/a.o`; then `llvm-mc -filetype=obj -triple=x86_64 %t/b.s -o %t/b.o`; then `llvm-ar rc %t/b.a %t/b.o`; then `ld.lld -shared %t/a.o %t/b.a --version-script=%t/ver -o %t.so`. Later `RUN:` lines, when present, repeat the same fixture with alternate linker modes, object encodings, output inspections, or negative diagnostics. Embedded split-file inputs are present: `a.s`, `b.s`, `ver`. The assembly declarations provide the symbols, sections, relocations, or script fragments that `ld.lld` consumes before LLVM inspection tools compare the output.

## Dependencies
The file depends on LLVM lit substitutions (`%s`, `%t`, `%S`) and the tools named above. Feature gating is `REQUIRES: x86`. In-file split inputs: `a.s`, `b.s`, `ver`.

## Integration Points
This test integrates `ld.lld` command-line parsing, ELF target/writer behavior, assembler-produced object files, and LLVM read/objdump/dwarfdump checks. `FileCheck` prefixes `CHECK`, `NO`, `NO-NOT` define the observable contract for this source. The report treats those prefixes as the main integration boundary because they encode the expected symbols, headers, sections, relocations, disassembly, or diagnostics.

## Risks
The main risk is drift in exact ELF layout, symbol values, relocation records, dynamic tags, or diagnostic text expected by FileCheck.

## Test and Build Signals
A passing signal is successful execution of the lit `RUN:` pipeline and exact `FileCheck` matching for `CHECK`, `NO`, `NO-NOT`. The build signal is target-gated by `x86` and exercises `ld.lld`, `llvm-mc`, `llvm-readelf`, `llvm-ar`, `split-file`, `rm`. 
