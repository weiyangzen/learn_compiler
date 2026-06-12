# Research: sources/llvm-project/lld/test/ELF/execute-only-mixed-data.s

## Purpose
This report covers the listed LLD ELF lit assembly test for execute-only segment behavior. It summarizes only this source file, including its RUN pipeline, FileCheck contracts, assembly inputs, and linker behavior under test.

## Important APIs and Data Structures
- Lit directives: 13 `RUN:` line(s); `REQUIRES` `aarch64`.
- Tool interfaces: `ld.lld`, `llvm-mc`, `FileCheck`, `not`.
- LLD command-line surface: `--execute-only`.
- ELF/DWARF/relocation entities: none observed.
- Assembly data structures: sections `.rodata.foo`, `.rodata.bar`; symbols none observed.

## Control Flow
The test flow begins with `llvm-mc -filetype=obj -triple=aarch64-linux-none %s -o %t.o`; then `echo "SECTIONS \`; then `{ \`; then `.text : { *(.text) *(.rodata.foo) } \`; then `.rodata : { *(.rodata.bar) } \`. Later `RUN:` lines, when present, repeat the same fixture with alternate linker modes, object encodings, output inspections, or negative diagnostics. The assembly declarations provide the symbols, sections, relocations, or script fragments that `ld.lld` consumes before LLVM inspection tools compare the output.

## Dependencies
The file depends on LLVM lit substitutions (`%s`, `%t`, `%S`) and the tools named above. Feature gating is `REQUIRES: aarch64`. 

## Integration Points
This test integrates `ld.lld` command-line parsing, ELF target/writer behavior, assembler-produced object files, and LLVM read/objdump/dwarfdump checks. `FileCheck` prefixes `CHECK` define the observable contract for this source. The report treats those prefixes as the main integration boundary because they encode the expected symbols, headers, sections, relocations, disassembly, or diagnostics.

## Risks
The main risk is drift in exact ELF layout, symbol values, relocation records, dynamic tags, or diagnostic text expected by FileCheck. Negative commands also require the intended failure status and stable diagnostics.

## Test and Build Signals
A passing signal is successful execution of the lit `RUN:` pipeline and exact `FileCheck` matching for `CHECK`. The build signal is target-gated by `aarch64` and exercises `ld.lld`, `llvm-mc`, `not`. The file includes `not` negative paths, so failure output is part of the test surface. 
