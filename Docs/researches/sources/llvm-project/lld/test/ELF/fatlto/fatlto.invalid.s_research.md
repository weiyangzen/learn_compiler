# Research: sources/llvm-project/lld/test/ELF/fatlto/fatlto.invalid.s

## Purpose
This report covers the listed LLD ELF lit assembly test for fat LTO diagnostics. It summarizes only this source file, including its RUN pipeline, FileCheck contracts, assembly inputs, and linker behavior under test.

## Important APIs and Data Structures
- Lit directives: 2 `RUN:` line(s); `REQUIRES` `x86`; `XFAIL` `main-run-twice`.
- Tool interfaces: `ld.lld`, `llvm-mc`, `FileCheck`, `not`.
- LLD command-line surface: `--fat-lto-objects`.
- ELF/DWARF/relocation entities: `@progbits`.
- Assembly data structures: sections `.llvm.lto`; symbols none observed.

## Control Flow
The test flow begins with `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t`; then `not ld.lld %t -o /dev/null --fat-lto-objects 2>&1 | FileCheck %s`. Later `RUN:` lines, when present, repeat the same fixture with alternate linker modes, object encodings, output inspections, or negative diagnostics. The assembly declarations provide the symbols, sections, relocations, or script fragments that `ld.lld` consumes before LLVM inspection tools compare the output.

## Dependencies
The file depends on LLVM lit substitutions (`%s`, `%t`, `%S`) and the tools named above. Feature gating is `REQUIRES: x86`. Expected-failure conditions: main-run-twice. 

## Integration Points
This test integrates `ld.lld` command-line parsing, ELF target/writer behavior, assembler-produced object files, and LLVM read/objdump/dwarfdump checks. `FileCheck` prefixes `CHECK` define the observable contract for this source. The report treats those prefixes as the main integration boundary because they encode the expected symbols, headers, sections, relocations, disassembly, or diagnostics.

## Risks
The main risk is drift in exact ELF layout, symbol values, relocation records, dynamic tags, or diagnostic text expected by FileCheck. Negative commands also require the intended failure status and stable diagnostics.

## Test and Build Signals
A passing signal is successful execution of the lit `RUN:` pipeline and exact `FileCheck` matching for `CHECK`. The build signal is target-gated by `x86` and exercises `ld.lld`, `llvm-mc`, `not`. The file includes `not` negative paths, so failure output is part of the test surface. 
