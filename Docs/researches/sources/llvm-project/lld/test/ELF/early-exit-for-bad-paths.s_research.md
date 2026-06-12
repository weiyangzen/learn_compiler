# Research: sources/llvm-project/lld/test/ELF/early-exit-for-bad-paths.s

## Purpose
This report covers the listed LLD ELF lit assembly test for early diagnostics for bad paths. It summarizes only this source file, including its RUN pipeline, FileCheck contracts, assembly inputs, and linker behavior under test.

## Important APIs and Data Structures
- Lit directives: 16 `RUN:` line(s); `REQUIRES` `x86`.
- Tool interfaces: `ld.lld`, `llvm-mc`, `FileCheck`, `not`.
- LLD command-line surface: none observed.
- ELF/DWARF/relocation entities: none observed.
- Assembly data structures: sections none observed; symbols `_start`.

## Control Flow
The test flow begins with `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t.o`; then `not ld.lld %t.o -o does_not_exist/output 2>&1 | \`; then `FileCheck %s -check-prefixes=NO-DIR-OUTPUT,CHECK`; then `not ld.lld %t.o -o %s/dir_is_a_file 2>&1 | \`; then `FileCheck %s -check-prefixes=DIR-IS-OUTPUT,CHECK`. Later `RUN:` lines, when present, repeat the same fixture with alternate linker modes, object encodings, output inspections, or negative diagnostics. The assembly declarations provide the symbols, sections, relocations, or script fragments that `ld.lld` consumes before LLVM inspection tools compare the output.

## Dependencies
The file depends on LLVM lit substitutions (`%s`, `%t`, `%S`) and the tools named above. Feature gating is `REQUIRES: x86`. 

## Integration Points
This test integrates `ld.lld` command-line parsing, ELF target/writer behavior, assembler-produced object files, and LLVM read/objdump/dwarfdump checks. `FileCheck` prefixes `NO-DIR-OUTPUT`, `CHECK`, `DIR-IS-OUTPUT`, `NO-DIR-MAP`, `DIR-IS-MAP`, `ROOT`, `CHECK-NOT` define the observable contract for this source. The report treats those prefixes as the main integration boundary because they encode the expected symbols, headers, sections, relocations, disassembly, or diagnostics.

## Risks
The main risk is drift in exact ELF layout, symbol values, relocation records, dynamic tags, or diagnostic text expected by FileCheck. Negative commands also require the intended failure status and stable diagnostics.

## Test and Build Signals
A passing signal is successful execution of the lit `RUN:` pipeline and exact `FileCheck` matching for `NO-DIR-OUTPUT`, `CHECK`, `DIR-IS-OUTPUT`, `NO-DIR-MAP`, `DIR-IS-MAP`, `ROOT`, `CHECK-NOT`. The build signal is target-gated by `x86` and exercises `ld.lld`, `llvm-mc`, `not`. The file includes `not` negative paths, so failure output is part of the test surface. 
