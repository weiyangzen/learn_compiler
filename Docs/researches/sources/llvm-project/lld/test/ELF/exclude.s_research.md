# Research: sources/llvm-project/lld/test/ELF/exclude.s

## Purpose
This report covers the listed LLD ELF lit assembly test for --exclude-libs and symbol exclusion. It summarizes only this source file, including its RUN pipeline, FileCheck contracts, assembly inputs, and linker behavior under test.

## Important APIs and Data Structures
- Lit directives: 5 `RUN:` line(s); `REQUIRES` `x86`.
- Tool interfaces: `ld.lld`, `llvm-mc`, `llvm-objdump`, `FileCheck`.
- LLD command-line surface: `-r`.
- ELF/DWARF/relocation entities: none observed.
- Assembly data structures: sections `.aaa`, `.bbb`; symbols `_start`.

## Control Flow
The test flow begins with `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t`; then `ld.lld -o %t1 %t`; then `llvm-objdump --section-headers %t1 | FileCheck %s`; then `ld.lld -r -o %t1 %t`; then `llvm-objdump --section-headers %t1 | FileCheck --check-prefix=RELOCATABLE %s`. Later `RUN:` lines, when present, repeat the same fixture with alternate linker modes, object encodings, output inspections, or negative diagnostics. The assembly declarations provide the symbols, sections, relocations, or script fragments that `ld.lld` consumes before LLVM inspection tools compare the output.

## Dependencies
The file depends on LLVM lit substitutions (`%s`, `%t`, `%S`) and the tools named above. Feature gating is `REQUIRES: x86`. 

## Integration Points
This test integrates `ld.lld` command-line parsing, ELF target/writer behavior, assembler-produced object files, and LLVM read/objdump/dwarfdump checks. `FileCheck` prefixes `CHECK`, `RELOCATABLE`, `CHECK-NOT` define the observable contract for this source. The report treats those prefixes as the main integration boundary because they encode the expected symbols, headers, sections, relocations, disassembly, or diagnostics.

## Risks
The main risk is drift in exact ELF layout, symbol values, relocation records, dynamic tags, or diagnostic text expected by FileCheck.

## Test and Build Signals
A passing signal is successful execution of the lit `RUN:` pipeline and exact `FileCheck` matching for `CHECK`, `RELOCATABLE`, `CHECK-NOT`. The build signal is target-gated by `x86` and exercises `ld.lld`, `llvm-mc`, `llvm-objdump`. 
