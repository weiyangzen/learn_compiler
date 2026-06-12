# Research: sources/llvm-project/lld/test/ELF/gc-sections-startstop.s

## Purpose
This report covers the listed LLD ELF lit assembly test for --gc-sections retention and removal. It summarizes only this source file, including its RUN pipeline, FileCheck contracts, assembly inputs, and linker behavior under test.

## Important APIs and Data Structures
- Lit directives: 10 `RUN:` line(s); `REQUIRES` `x86`.
- Tool interfaces: `ld.lld`, `llvm-mc`, `llvm-readelf`, `FileCheck`.
- LLD command-line surface: `--gc-sections`, `-shared`, `--soname`, `-z`.
- ELF/DWARF/relocation entities: `@progbits`.
- Assembly data structures: sections `.text`, `__data`, `.text.f`, `.text.g`, `__libc_atexit`; symbols `__start___data`, `__stop___data`, `__start___libc_atexit`, `__stop___libc_atexit`, `_start`, `f`, `g`.

## Control Flow
The test flow begins with `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t.o`; then `ld.lld %t.o --gc-sections -o %t`; then `llvm-readelf -s %t | FileCheck %s`; then `echo ".global __start___data; __start___data:" > %t2.s`; then `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %t2.s -o %t2.o`. Later `RUN:` lines, when present, repeat the same fixture with alternate linker modes, object encodings, output inspections, or negative diagnostics. The assembly declarations provide the symbols, sections, relocations, or script fragments that `ld.lld` consumes before LLVM inspection tools compare the output.

## Dependencies
The file depends on LLVM lit substitutions (`%s`, `%t`, `%S`) and the tools named above. Feature gating is `REQUIRES: x86`. 

## Integration Points
This test integrates `ld.lld` command-line parsing, ELF target/writer behavior, assembler-produced object files, and LLVM read/objdump/dwarfdump checks. `FileCheck` prefixes `CHECK`, `NOGC`, `CHECK-NOT` define the observable contract for this source. The report treats those prefixes as the main integration boundary because they encode the expected symbols, headers, sections, relocations, disassembly, or diagnostics.

## Risks
The main risk is drift in exact ELF layout, symbol values, relocation records, dynamic tags, or diagnostic text expected by FileCheck. Section-GC cases are sensitive to root-set and relocation-graph changes.

## Test and Build Signals
A passing signal is successful execution of the lit `RUN:` pipeline and exact `FileCheck` matching for `CHECK`, `NOGC`, `CHECK-NOT`. The build signal is target-gated by `x86` and exercises `ld.lld`, `llvm-mc`, `llvm-readelf`. 
