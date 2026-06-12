# Research: sources/llvm-project/lld/test/ELF/gc-collect-undefined.s

## Purpose
This report covers the listed LLD ELF lit assembly test for section garbage collection edge cases. It summarizes only this source file, including its RUN pipeline, FileCheck contracts, assembly inputs, and linker behavior under test.

## Important APIs and Data Structures
- Lit directives: 3 `RUN:` line(s); `REQUIRES` `x86`.
- Tool interfaces: `ld.lld`, `llvm-mc`, `FileCheck`, `llvm-nm`.
- LLD command-line surface: `--gc-sections`, `-shared`.
- ELF/DWARF/relocation entities: none observed.
- Assembly data structures: sections `.data.foo`, `.bata.baz`; symbols `foo`, `bar`, `qux`, `baz`.

## Control Flow
The test flow begins with `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t`; then `ld.lld %t -o %tout --gc-sections -shared`; then `llvm-nm -D %tout | FileCheck %s`. Later `RUN:` lines, when present, repeat the same fixture with alternate linker modes, object encodings, output inspections, or negative diagnostics. The assembly declarations provide the symbols, sections, relocations, or script fragments that `ld.lld` consumes before LLVM inspection tools compare the output.

## Dependencies
The file depends on LLVM lit substitutions (`%s`, `%t`, `%S`) and the tools named above. Feature gating is `REQUIRES: x86`. 

## Integration Points
This test integrates `ld.lld` command-line parsing, ELF target/writer behavior, assembler-produced object files, and LLVM read/objdump/dwarfdump checks. `FileCheck` prefixes `CHECK`, `CHECK-NOT` define the observable contract for this source. The report treats those prefixes as the main integration boundary because they encode the expected symbols, headers, sections, relocations, disassembly, or diagnostics.

## Risks
The main risk is drift in exact ELF layout, symbol values, relocation records, dynamic tags, or diagnostic text expected by FileCheck. Section-GC cases are sensitive to root-set and relocation-graph changes.

## Test and Build Signals
A passing signal is successful execution of the lit `RUN:` pipeline and exact `FileCheck` matching for `CHECK`, `CHECK-NOT`. The build signal is target-gated by `x86` and exercises `ld.lld`, `llvm-mc`, `llvm-nm`. 
