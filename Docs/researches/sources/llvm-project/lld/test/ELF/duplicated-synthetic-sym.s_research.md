# Research: sources/llvm-project/lld/test/ELF/duplicated-synthetic-sym.s

## Purpose
This report covers the listed LLD ELF lit assembly test for duplicate PLT or synthetic-symbol handling. It summarizes only this source file, including its RUN pipeline, FileCheck contracts, assembly inputs, and linker behavior under test.

## Important APIs and Data Structures
- Lit directives: 5 `RUN:` line(s); `REQUIRES` `x86`.
- Tool interfaces: `ld.lld`, `llvm-mc`, `FileCheck`, `not`, `rm`, `mkdir`, `cd`.
- LLD command-line surface: `--format`.
- ELF/DWARF/relocation entities: none observed.
- Assembly data structures: sections none observed; symbols `_binary_file_bin_start`.

## Control Flow
The test flow begins with `rm -rf %t && mkdir %t && cd %t`; then `llvm-mc -filetype=obj -triple=x86_64 %s -o a.o`; then `echo > file.bin`; then `not ld.lld a.o --format=binary file.bin 2>&1 | FileCheck %s`; then `not ld.lld a.o --format binary file.bin 2>&1 | FileCheck %s`. Later `RUN:` lines, when present, repeat the same fixture with alternate linker modes, object encodings, output inspections, or negative diagnostics. The assembly declarations provide the symbols, sections, relocations, or script fragments that `ld.lld` consumes before LLVM inspection tools compare the output.

## Dependencies
The file depends on LLVM lit substitutions (`%s`, `%t`, `%S`) and the tools named above. Feature gating is `REQUIRES: x86`. 

## Integration Points
This test integrates `ld.lld` command-line parsing, ELF target/writer behavior, assembler-produced object files, and LLVM read/objdump/dwarfdump checks. `FileCheck` prefixes `CHECK`, `CHECK-NEXT` define the observable contract for this source. The report treats those prefixes as the main integration boundary because they encode the expected symbols, headers, sections, relocations, disassembly, or diagnostics.

## Risks
The main risk is drift in exact ELF layout, symbol values, relocation records, dynamic tags, or diagnostic text expected by FileCheck. Negative commands also require the intended failure status and stable diagnostics.

## Test and Build Signals
A passing signal is successful execution of the lit `RUN:` pipeline and exact `FileCheck` matching for `CHECK`, `CHECK-NEXT`. The build signal is target-gated by `x86` and exercises `ld.lld`, `llvm-mc`, `not`, `rm`, `mkdir`, `cd`. The file includes `not` negative paths, so failure output is part of the test surface. 
