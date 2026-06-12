# Research: sources/llvm-project/lld/test/ELF/eh-frame-negative-pcrel-sdata4.s

## Purpose
This report covers the listed LLD ELF lit assembly test for .eh_frame parsing and relocation. It summarizes only this source file, including its RUN pipeline, FileCheck contracts, assembly inputs, and linker behavior under test.

## Important APIs and Data Structures
- Lit directives: 4 `RUN:` line(s); `REQUIRES` `x86`.
- Tool interfaces: `ld.lld`, `llvm-mc`, `llvm-readobj`, `FileCheck`.
- LLD command-line surface: `--eh-frame-hdr`, `--script`, `--section-start`.
- ELF/DWARF/relocation entities: `DW_EH_PE_sdata4`, `DW_EH_PE_pcrel`, `@unwind`.
- Assembly data structures: sections `.eh_frame`, `.text`; symbols `_start`, `fde`.

## Control Flow
The test flow begins with `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t.o`; then `echo "SECTIONS { .text : { *(.text) } .eh_frame : { *(.eh_frame) } }" > %t.script`; then `ld.lld --eh-frame-hdr --script %t.script --section-start .text=0x1000 %t.o -o %t`; then `llvm-readobj -S --section-data %t | FileCheck %s`. Later `RUN:` lines, when present, repeat the same fixture with alternate linker modes, object encodings, output inspections, or negative diagnostics. The assembly declarations provide the symbols, sections, relocations, or script fragments that `ld.lld` consumes before LLVM inspection tools compare the output.

## Dependencies
The file depends on LLVM lit substitutions (`%s`, `%t`, `%S`) and the tools named above. Feature gating is `REQUIRES: x86`. 

## Integration Points
This test integrates `ld.lld` command-line parsing, ELF target/writer behavior, assembler-produced object files, and LLVM read/objdump/dwarfdump checks. `FileCheck` prefixes `CHECK`, `CHECK-NEXT` define the observable contract for this source. The report treats those prefixes as the main integration boundary because they encode the expected symbols, headers, sections, relocations, disassembly, or diagnostics.

## Risks
The main risk is drift in exact ELF layout, symbol values, relocation records, dynamic tags, or diagnostic text expected by FileCheck. EH-frame cases are especially sensitive to CIE/FDE encodings and addends.

## Test and Build Signals
A passing signal is successful execution of the lit `RUN:` pipeline and exact `FileCheck` matching for `CHECK`, `CHECK-NEXT`. The build signal is target-gated by `x86` and exercises `ld.lld`, `llvm-mc`, `llvm-readobj`. 
