# Research: sources/llvm-project/lld/test/ELF/gc-sections-print.s

## Purpose
This report covers the listed LLD ELF lit assembly test for --gc-sections retention and removal. It summarizes only this source file, including its RUN pipeline, FileCheck contracts, assembly inputs, and linker behavior under test.

## Important APIs and Data Structures
- Lit directives: 11 `RUN:` line(s); `REQUIRES` `x86`.
- Tool interfaces: `ld.lld`, `llvm-mc`, `FileCheck`, `not`, `rm`.
- LLD command-line surface: `--gc-sections`, `--print-gc-sections`, `--no-print-gc-sections`.
- ELF/DWARF/relocation entities: `@progbits`.
- Assembly data structures: sections `.text.a`, `.text.x`, `.text.y`; symbols `_start`, `a`, `x`, `y`.

## Control Flow
The test flow begins with `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t`; then `ld.lld %t --gc-sections --print-gc-sections -o %t2 2>&1 | FileCheck -check-prefix=PRINT %s`; then `ld.lld %t --gc-sections --print-gc-sections=- -o %t2 2>&1 | FileCheck -check-prefix=PRINT %s`; then `ld.lld %t --gc-sections --print-gc-sections=%t.txt -o %t2`; then `FileCheck --check-prefix=PRINT %s --input-file=%t.txt`. Later `RUN:` lines, when present, repeat the same fixture with alternate linker modes, object encodings, output inspections, or negative diagnostics. The assembly declarations provide the symbols, sections, relocations, or script fragments that `ld.lld` consumes before LLVM inspection tools compare the output.

## Dependencies
The file depends on LLVM lit substitutions (`%s`, `%t`, `%S`) and the tools named above. Feature gating is `REQUIRES: x86`. 

## Integration Points
This test integrates `ld.lld` command-line parsing, ELF target/writer behavior, assembler-produced object files, and LLVM read/objdump/dwarfdump checks. `FileCheck` prefixes `PRINT`, `NOPRINT`, `ERR`, `PRINT-NEXT`, `NOPRINT-NOT` define the observable contract for this source. The report treats those prefixes as the main integration boundary because they encode the expected symbols, headers, sections, relocations, disassembly, or diagnostics.

## Risks
The main risk is drift in exact ELF layout, symbol values, relocation records, dynamic tags, or diagnostic text expected by FileCheck. Section-GC cases are sensitive to root-set and relocation-graph changes. Negative commands also require the intended failure status and stable diagnostics.

## Test and Build Signals
A passing signal is successful execution of the lit `RUN:` pipeline and exact `FileCheck` matching for `PRINT`, `NOPRINT`, `ERR`, `PRINT-NEXT`, `NOPRINT-NOT`. The build signal is target-gated by `x86` and exercises `ld.lld`, `llvm-mc`, `not`, `rm`. The file includes `not` negative paths, so failure output is part of the test surface. 
