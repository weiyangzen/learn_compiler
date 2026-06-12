# Research: sources/llvm-project/lld/test/ELF/defsym.s

## Purpose
This report covers the listed LLD ELF lit assembly test for --defsym symbol definition and expression parsing. It summarizes only this source file, including its RUN pipeline, FileCheck contracts, assembly inputs, and linker behavior under test.

## Important APIs and Data Structures
- Lit directives: 16 `RUN:` line(s); `REQUIRES` `x86`.
- Tool interfaces: `ld.lld`, `llvm-mc`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, `not`.
- LLD command-line surface: `--defsym`.
- ELF/DWARF/relocation entities: none observed.
- Assembly data structures: sections none observed; symbols `foo1`, `_start`.

## Control Flow
The test flow begins with `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t.o`; then `ld.lld -o %t %t.o --defsym=foo2=foo1`; then `llvm-readelf -s %t | FileCheck %s`; then `llvm-objdump -d --print-imm-hex %t | FileCheck %s --check-prefix=USE`; then `ld.lld -o %t2 %t.o --defsym '"foo2"=foo1'`. Later `RUN:` lines, when present, repeat the same fixture with alternate linker modes, object encodings, output inspections, or negative diagnostics. The assembly declarations provide the symbols, sections, relocations, or script fragments that `ld.lld` consumes before LLVM inspection tools compare the output.

## Dependencies
The file depends on LLVM lit substitutions (`%s`, `%t`, `%S`) and the tools named above. Feature gating is `REQUIRES: x86`. 

## Integration Points
This test integrates `ld.lld` command-line parsing, ELF target/writer behavior, assembler-produced object files, and LLVM read/objdump/dwarfdump checks. `FileCheck` prefixes `CHECK`, `USE`, `ERR`, `ABS`, `EXPR`, `ERR1`, `ERR2`, `ERR3`, `ERR-NEXT`, `CHECK-DAG`, `USE-EMPTY`, `USE-NEXT`, `EXPR-DAG` define the observable contract for this source. The report treats those prefixes as the main integration boundary because they encode the expected symbols, headers, sections, relocations, disassembly, or diagnostics.

## Risks
The main risk is drift in exact ELF layout, symbol values, relocation records, dynamic tags, or diagnostic text expected by FileCheck. Negative commands also require the intended failure status and stable diagnostics.

## Test and Build Signals
A passing signal is successful execution of the lit `RUN:` pipeline and exact `FileCheck` matching for `CHECK`, `USE`, `ERR`, `ABS`, `EXPR`, `ERR1`, `ERR2`, `ERR3`, `ERR-NEXT`, `CHECK-DAG`, `USE-EMPTY`, `USE-NEXT`, `EXPR-DAG`. The build signal is target-gated by `x86` and exercises `ld.lld`, `llvm-mc`, `llvm-readelf`, `llvm-objdump`, `not`. The file includes `not` negative paths, so failure output is part of the test surface. 
