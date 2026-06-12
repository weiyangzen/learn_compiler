# Research: sources/llvm-project/lld/test/ELF/export-symbols.s

## Purpose
This report covers the listed LLD ELF lit assembly test for dynamic export controls. It summarizes only this source file, including its RUN pipeline, FileCheck contracts, assembly inputs, and linker behavior under test.

## Important APIs and Data Structures
- Lit directives: 12 `RUN:` line(s); `REQUIRES` `x86`.
- Tool interfaces: `ld.lld`, `llvm-mc`, `llvm-readelf`, `FileCheck`.
- LLD command-line surface: `--shared`, `--fatal-warnings`, `--defsym`, `--export-dynamic`, `--dynamic-list`, `--no-export-dynamic`.
- ELF/DWARF/relocation entities: none observed.
- Assembly data structures: sections none observed; symbols `undef_weak`, `weak_default`, `weak_internal`, `weak_hidden`, `weak_protected`, `shared`, `common`, `10`, `abs`, `hidden`, `_start`, `local`.

## Control Flow
The test flow begins with `echo "{ *; };" > %t.list`; then `echo ".globl shared" > %t.s ; echo "shared = 0xDEADBEEF" >> %t.s`; then `llvm-mc -filetype=obj -triple=x86_64 %t.s -o %t-shared.o`; then `ld.lld --shared %t-shared.o -o %t.so`; then `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o`. Later `RUN:` lines, when present, repeat the same fixture with alternate linker modes, object encodings, output inspections, or negative diagnostics. The assembly declarations provide the symbols, sections, relocations, or script fragments that `ld.lld` consumes before LLVM inspection tools compare the output.

## Dependencies
The file depends on LLVM lit substitutions (`%s`, `%t`, `%S`) and the tools named above. Feature gating is `REQUIRES: x86`. 

## Integration Points
This test integrates `ld.lld` command-line parsing, ELF target/writer behavior, assembler-produced object files, and LLVM read/objdump/dwarfdump checks. `FileCheck` prefixes `NO-EXPORT`, `EXPORT`, `NO-EXPORT-NEXT`, `EXPORT-NEXT` define the observable contract for this source. The report treats those prefixes as the main integration boundary because they encode the expected symbols, headers, sections, relocations, disassembly, or diagnostics.

## Risks
The main risk is drift in exact ELF layout, symbol values, relocation records, dynamic tags, or diagnostic text expected by FileCheck.

## Test and Build Signals
A passing signal is successful execution of the lit `RUN:` pipeline and exact `FileCheck` matching for `NO-EXPORT`, `EXPORT`, `NO-EXPORT-NEXT`, `EXPORT-NEXT`. The build signal is target-gated by `x86` and exercises `ld.lld`, `llvm-mc`, `llvm-readelf`. 
