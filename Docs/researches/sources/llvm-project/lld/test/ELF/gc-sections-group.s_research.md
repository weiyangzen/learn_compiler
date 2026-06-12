# Research: sources/llvm-project/lld/test/ELF/gc-sections-group.s

## Purpose
This report covers the listed LLD ELF lit assembly test for --gc-sections retention and removal. It summarizes only this source file, including its RUN pipeline, FileCheck contracts, assembly inputs, and linker behavior under test.

## Important APIs and Data Structures
- Lit directives: 19 `RUN:` line(s); `REQUIRES` `x86`.
- Tool interfaces: `ld.lld`, `llvm-mc`, `llvm-readobj`, `FileCheck`.
- LLD command-line surface: `--gc-sections`, `-e`.
- ELF/DWARF/relocation entities: `@note`, `@progbits`, `@nobits`.
- Assembly data structures: sections `.myanote.aaa`, `.mytext.aaa`, `.mybss.aaa`, `.mynote.aaa`, `.myanote.bbb`, `.mytext.bbb`, `.mybss.bbb`, `.mynote.bbb`, `.mynote.ccc`; symbols `anote_aaa`, `aaa`, `bss_aaa`, `note_aaa`, `anote_bbb`, `bbb`, `bss_bbb`, `note_bbb`.

## Control Flow
The test flow begins with `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o`; then `ld.lld --gc-sections %t.o -o %t.dead`; then `llvm-readobj -S %t.dead | FileCheck %s --check-prefix=CHECK-DEAD`; then `ld.lld --gc-sections %t.o -o %t -e anote_aaa`; then `llvm-readobj -S %t | FileCheck %s --check-prefix=CHECK-LIVE-GROUP`. Later `RUN:` lines, when present, repeat the same fixture with alternate linker modes, object encodings, output inspections, or negative diagnostics. The assembly declarations provide the symbols, sections, relocations, or script fragments that `ld.lld` consumes before LLVM inspection tools compare the output.

## Dependencies
The file depends on LLVM lit substitutions (`%s`, `%t`, `%S`) and the tools named above. Feature gating is `REQUIRES: x86`. 

## Integration Points
This test integrates `ld.lld` command-line parsing, ELF target/writer behavior, assembler-produced object files, and LLVM read/objdump/dwarfdump checks. `FileCheck` prefixes `CHECK-DEAD`, `CHECK-LIVE-GROUP`, `CHECK-LIVE-COMDAT`, `CHECK-DEAD-NOT`, `CHECK-LIVE-GROUP-NOT`, `CHECK-LIVE-COMDAT-NOT` define the observable contract for this source. The report treats those prefixes as the main integration boundary because they encode the expected symbols, headers, sections, relocations, disassembly, or diagnostics.

## Risks
The main risk is drift in exact ELF layout, symbol values, relocation records, dynamic tags, or diagnostic text expected by FileCheck. Section-GC cases are sensitive to root-set and relocation-graph changes.

## Test and Build Signals
A passing signal is successful execution of the lit `RUN:` pipeline and exact `FileCheck` matching for `CHECK-DEAD`, `CHECK-LIVE-GROUP`, `CHECK-LIVE-COMDAT`, `CHECK-DEAD-NOT`, `CHECK-LIVE-GROUP-NOT`, `CHECK-LIVE-COMDAT-NOT`. The build signal is target-gated by `x86` and exercises `ld.lld`, `llvm-mc`, `llvm-readobj`. 
