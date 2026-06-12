# Research: sources/llvm-project/lld/test/ELF/emit-relocs-synthetic.s

## Purpose
This report covers the listed LLD ELF lit assembly test for --emit-relocs relocation preservation. It summarizes only this source file, including its RUN pipeline, FileCheck contracts, assembly inputs, and linker behavior under test.

## Important APIs and Data Structures
- Lit directives: 6 `RUN:` line(s); `REQUIRES` `x86`.
- Tool interfaces: `ld.lld`, `llvm-mc`, `llvm-objdump`, `FileCheck`, `split-file`, `rm`.
- LLD command-line surface: `--emit-relocs`, `--no-relax`.
- ELF/DWARF/relocation entities: `R_X86_64_PC32`, `R_X86_64_GOTPCRELX`, `@progbits`, `@nobits`.
- Assembly data structures: sections `.data`, `.bss`; symbols `_start`, `common`, `1`, `bss`.

## Control Flow
The test flow begins with `rm -rf %t && split-file %s %t`; then `llvm-mc -filetype=obj -triple=x86_64 %t/a.s -o %t/a.o`; then `ld.lld --emit-relocs --no-relax -T %t/1.t %t/a.o -o %t/a1`; then `llvm-objdump --no-print-imm-hex -dr %t/a1 | FileCheck %s --check-prefixes=CHECK,CHECK1`; then `ld.lld --emit-relocs --no-relax -T %t/2.t %t/a.o -o %t/a2`. Later `RUN:` lines, when present, repeat the same fixture with alternate linker modes, object encodings, output inspections, or negative diagnostics. Embedded split-file inputs are present: `a.s`, `1.t`, `2.t`. The assembly declarations provide the symbols, sections, relocations, or script fragments that `ld.lld` consumes before LLVM inspection tools compare the output.

## Dependencies
The file depends on LLVM lit substitutions (`%s`, `%t`, `%S`) and the tools named above. Feature gating is `REQUIRES: x86`. In-file split inputs: `a.s`, `1.t`, `2.t`.

## Integration Points
This test integrates `ld.lld` command-line parsing, ELF target/writer behavior, assembler-produced object files, and LLVM read/objdump/dwarfdump checks. `FileCheck` prefixes `CHECK`, `CHECK1`, `CHECK2`, `CHECK-NEXT`, `CHECK1-NEXT`, `CHECK2-NEXT` define the observable contract for this source. The report treats those prefixes as the main integration boundary because they encode the expected symbols, headers, sections, relocations, disassembly, or diagnostics.

## Risks
The main risk is drift in exact ELF layout, symbol values, relocation records, dynamic tags, or diagnostic text expected by FileCheck.

## Test and Build Signals
A passing signal is successful execution of the lit `RUN:` pipeline and exact `FileCheck` matching for `CHECK`, `CHECK1`, `CHECK2`, `CHECK-NEXT`, `CHECK1-NEXT`, `CHECK2-NEXT`. The build signal is target-gated by `x86` and exercises `ld.lld`, `llvm-mc`, `llvm-objdump`, `split-file`, `rm`. 
