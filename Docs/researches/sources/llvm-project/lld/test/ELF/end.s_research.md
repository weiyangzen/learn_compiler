# Research: sources/llvm-project/lld/test/ELF/end.s

## Purpose
This report covers the listed LLD ELF lit assembly test for end. It summarizes only this source file, including its RUN pipeline, FileCheck contracts, assembly inputs, and linker behavior under test.

## Important APIs and Data Structures
- Lit directives: 5 `RUN:` line(s); `REQUIRES` `x86`.
- Tool interfaces: `ld.lld`, `llvm-mc`, `llvm-readelf`, `llvm-readobj`, `FileCheck`.
- LLD command-line surface: `-r`.
- ELF/DWARF/relocation entities: none observed.
- Assembly data structures: sections `.text`, `.data`, `.bss`; symbols `_start`, `_end`.

## Control Flow
The test flow begins with `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t.o`; then `ld.lld %t.o -o %t`; then `llvm-readobj --sections --symbols %t | FileCheck %s --check-prefix=DEFAULT`; then `ld.lld -r %t.o -o %t`; then `llvm-readelf -s %t | FileCheck %s --check-prefix=RELOCATABLE`. Later `RUN:` lines, when present, repeat the same fixture with alternate linker modes, object encodings, output inspections, or negative diagnostics. The assembly declarations provide the symbols, sections, relocations, or script fragments that `ld.lld` consumes before LLVM inspection tools compare the output.

## Dependencies
The file depends on LLVM lit substitutions (`%s`, `%t`, `%S`) and the tools named above. Feature gating is `REQUIRES: x86`. 

## Integration Points
This test integrates `ld.lld` command-line parsing, ELF target/writer behavior, assembler-produced object files, and LLVM read/objdump/dwarfdump checks. `FileCheck` prefixes `DEFAULT`, `RELOCATABLE`, `DEFAULT-NEXT` define the observable contract for this source. The report treats those prefixes as the main integration boundary because they encode the expected symbols, headers, sections, relocations, disassembly, or diagnostics.

## Risks
The main risk is drift in exact ELF layout, symbol values, relocation records, dynamic tags, or diagnostic text expected by FileCheck.

## Test and Build Signals
A passing signal is successful execution of the lit `RUN:` pipeline and exact `FileCheck` matching for `DEFAULT`, `RELOCATABLE`, `DEFAULT-NEXT`. The build signal is target-gated by `x86` and exercises `ld.lld`, `llvm-mc`, `llvm-readelf`, `llvm-readobj`. 
