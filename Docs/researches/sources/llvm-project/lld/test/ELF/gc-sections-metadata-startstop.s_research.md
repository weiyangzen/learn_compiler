# Research: sources/llvm-project/lld/test/ELF/gc-sections-metadata-startstop.s

## Purpose
This report covers the listed LLD ELF lit assembly test for --gc-sections retention and removal. It summarizes only this source file, including its RUN pipeline, FileCheck contracts, assembly inputs, and linker behavior under test.

## Important APIs and Data Structures
- Lit directives: 7 `RUN:` line(s); `REQUIRES` `x86`.
- Tool interfaces: `ld.lld`, `llvm-mc`, `llvm-readelf`, `llvm-objdump`, `FileCheck`.
- LLD command-line surface: `--gc-sections`, `-z`.
- ELF/DWARF/relocation entities: `@progbits`.
- Assembly data structures: sections `xx`, `.foo`, `yy`; symbols `__start_xx`, `__start_yy`, `_start`.

## Control Flow
The test flow begins with `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t.o`; then `ld.lld --gc-sections -z start-stop-gc -z nostart-stop-gc %t.o -o %t`; then `llvm-objdump --section-headers -t %t | FileCheck %s`; then `ld.lld --gc-sections %t.o -o %t`; then `llvm-readelf -S -s %t | FileCheck %s --check-prefix=GC`. Later `RUN:` lines, when present, repeat the same fixture with alternate linker modes, object encodings, output inspections, or negative diagnostics. The assembly declarations provide the symbols, sections, relocations, or script fragments that `ld.lld` consumes before LLVM inspection tools compare the output.

## Dependencies
The file depends on LLVM lit substitutions (`%s`, `%t`, `%S`) and the tools named above. Feature gating is `REQUIRES: x86`. 

## Integration Points
This test integrates `ld.lld` command-line parsing, ELF target/writer behavior, assembler-produced object files, and LLVM read/objdump/dwarfdump checks. `FileCheck` prefixes `CHECK`, `GC`, `CHECK-NOT`, `GC-NOT` define the observable contract for this source. The report treats those prefixes as the main integration boundary because they encode the expected symbols, headers, sections, relocations, disassembly, or diagnostics.

## Risks
The main risk is drift in exact ELF layout, symbol values, relocation records, dynamic tags, or diagnostic text expected by FileCheck. Section-GC cases are sensitive to root-set and relocation-graph changes.

## Test and Build Signals
A passing signal is successful execution of the lit `RUN:` pipeline and exact `FileCheck` matching for `CHECK`, `GC`, `CHECK-NOT`, `GC-NOT`. The build signal is target-gated by `x86` and exercises `ld.lld`, `llvm-mc`, `llvm-readelf`, `llvm-objdump`. 
