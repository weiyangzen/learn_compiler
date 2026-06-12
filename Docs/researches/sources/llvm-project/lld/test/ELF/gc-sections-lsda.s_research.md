# Research: sources/llvm-project/lld/test/ELF/gc-sections-lsda.s

## Purpose
This report covers the listed LLD ELF lit assembly test for --gc-sections retention and removal. It summarizes only this source file, including its RUN pipeline, FileCheck contracts, assembly inputs, and linker behavior under test.

## Important APIs and Data Structures
- Lit directives: 7 `RUN:` line(s); `REQUIRES` `x86`.
- Tool interfaces: `ld.lld`, `llvm-mc`, `FileCheck`.
- LLD command-line surface: `--gc-sections`, `--print-gc-sections`.
- ELF/DWARF/relocation entities: `@progbits`.
- Assembly data structures: sections `.text._Z3foov`, `.text._Z6comdatv`, `.text._Z9linkorderv`, `.gcc_except_table._Z3foov`, `.gcc_except_table._Z6comdatv`, `.gcc_except_table._Z9linkorderv`; symbols `_Z3foov`, `_Z6comdatv`, `_Z9linkorderv`.

## Control Flow
The test flow begins with `llvm-mc %s -o %t.o -filetype=obj -triple=x86_64-pc-linux`; then `ld.lld --gc-sections --print-gc-sections -u _Z3foov %t.o -o /dev/null | \`; then `FileCheck %s --implicit-check-not=.gcc_except_table`; then `ld.lld --gc-sections --print-gc-sections -u _Z6comdatv -u _Z9linkorderv %t.o -o /dev/null | \`; then `FileCheck /dev/null --implicit-check-not=.gcc_except_table`. Later `RUN:` lines, when present, repeat the same fixture with alternate linker modes, object encodings, output inspections, or negative diagnostics. The assembly declarations provide the symbols, sections, relocations, or script fragments that `ld.lld` consumes before LLVM inspection tools compare the output.

## Dependencies
The file depends on LLVM lit substitutions (`%s`, `%t`, `%S`) and the tools named above. Feature gating is `REQUIRES: x86`. 

## Integration Points
This test integrates `ld.lld` command-line parsing, ELF target/writer behavior, assembler-produced object files, and LLVM read/objdump/dwarfdump checks. `FileCheck` prefixes `CHECK`, `KEEP`, `CHECK-NEXT`, `KEEP-NOT` define the observable contract for this source. The report treats those prefixes as the main integration boundary because they encode the expected symbols, headers, sections, relocations, disassembly, or diagnostics.

## Risks
The main risk is drift in exact ELF layout, symbol values, relocation records, dynamic tags, or diagnostic text expected by FileCheck. Section-GC cases are sensitive to root-set and relocation-graph changes.

## Test and Build Signals
A passing signal is successful execution of the lit `RUN:` pipeline and exact `FileCheck` matching for `CHECK`, `KEEP`, `CHECK-NEXT`, `KEEP-NOT`. The build signal is target-gated by `x86` and exercises `ld.lld`, `llvm-mc`. 
