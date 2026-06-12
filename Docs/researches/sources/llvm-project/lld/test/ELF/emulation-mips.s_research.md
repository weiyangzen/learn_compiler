# Research: sources/llvm-project/lld/test/ELF/emulation-mips.s

## Purpose
This report covers the listed LLD ELF lit assembly test for target emulation selection. It summarizes only this source file, including its RUN pipeline, FileCheck contracts, assembly inputs, and linker behavior under test.

## Important APIs and Data Structures
- Lit directives: 120 `RUN:` line(s); `REQUIRES` `mips`.
- Tool interfaces: `ld.lld`, `llvm-mc`, `llvm-readobj`, `FileCheck`.
- LLD command-line surface: `-m`, `-e`.
- ELF/DWARF/relocation entities: none observed.
- Assembly data structures: sections none observed; symbols `_start`.

## Control Flow
The test flow begins with `llvm-mc -filetype=obj -triple=mips-unknown-linux %s -o %tmips`; then `ld.lld -m elf32btsmip -e _start %tmips -o %t2mips`; then `llvm-readobj --file-headers %t2mips \`; then `| FileCheck -DOSABI=SystemV --check-prefix=MIPS %s`; then `ld.lld -m elf32btsmip_fbsd -e _start %tmips -o %t2mips`. Later `RUN:` lines, when present, repeat the same fixture with alternate linker modes, object encodings, output inspections, or negative diagnostics. The assembly declarations provide the symbols, sections, relocations, or script fragments that `ld.lld` consumes before LLVM inspection tools compare the output.

## Dependencies
The file depends on LLVM lit substitutions (`%s`, `%t`, `%S`) and the tools named above. Feature gating is `REQUIRES: mips`. 

## Integration Points
This test integrates `ld.lld` command-line parsing, ELF target/writer behavior, assembler-produced object files, and LLVM read/objdump/dwarfdump checks. `FileCheck` prefixes `MIPS`, `MIPSEL`, `MIPSN32`, `MIPSN32EL`, `MIPS64`, `MIPS64EL`, `MIPS-NEXT`, `MIPSEL-NEXT`, `MIPSN32-NEXT`, `MIPSN32EL-NEXT`, `MIPS64-NEXT`, `MIPS64EL-NEXT` define the observable contract for this source. The report treats those prefixes as the main integration boundary because they encode the expected symbols, headers, sections, relocations, disassembly, or diagnostics.

## Risks
The main risk is drift in exact ELF layout, symbol values, relocation records, dynamic tags, or diagnostic text expected by FileCheck.

## Test and Build Signals
A passing signal is successful execution of the lit `RUN:` pipeline and exact `FileCheck` matching for `MIPS`, `MIPSEL`, `MIPSN32`, `MIPSN32EL`, `MIPS64`, `MIPS64EL`, `MIPS-NEXT`, `MIPSEL-NEXT`, `MIPSN32-NEXT`, `MIPSN32EL-NEXT`, `MIPS64-NEXT`, `MIPS64EL-NEXT`. The build signal is target-gated by `mips` and exercises `ld.lld`, `llvm-mc`, `llvm-readobj`. 
