# Research: sources/llvm-project/lld/test/ELF/entry.s

## Purpose
This report covers the listed LLD ELF lit assembly test for entry point selection. It summarizes only this source file, including its RUN pipeline, FileCheck contracts, assembly inputs, and linker behavior under test.

## Important APIs and Data Structures
- Lit directives: 24 `RUN:` line(s); `REQUIRES` `x86`.
- Tool interfaces: `ld.lld`, `llvm-mc`, `llvm-readobj`, `FileCheck`.
- LLD command-line surface: `-e`, `-shared`, `--fatal-warnings`, `-r`, `--entry`.
- ELF/DWARF/relocation entities: none observed.
- Assembly data structures: sections `.text`; symbols `entry`.

## Control Flow
The test flow begins with `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t1`; then `ld.lld -e foobar %t1 -o %t2 2>&1 | FileCheck -check-prefix=WARN1 %s`; then `llvm-readobj --file-headers %t2 | FileCheck -check-prefix=NOENTRY %s`; then `ld.lld %t1 -o %t2 2>&1 | FileCheck -check-prefix=WARN2 %s`; then `llvm-readobj --file-headers %t2 | FileCheck -check-prefix=NOENTRY %s`. Later `RUN:` lines, when present, repeat the same fixture with alternate linker modes, object encodings, output inspections, or negative diagnostics. The assembly declarations provide the symbols, sections, relocations, or script fragments that `ld.lld` consumes before LLVM inspection tools compare the output.

## Dependencies
The file depends on LLVM lit substitutions (`%s`, `%t`, `%S`) and the tools named above. Feature gating is `REQUIRES: x86`. 

## Integration Points
This test integrates `ld.lld` command-line parsing, ELF target/writer behavior, assembler-produced object files, and LLVM read/objdump/dwarfdump checks. `FileCheck` prefixes `WARN1`, `NOENTRY`, `WARN2`, `WARN3`, `WARN4`, `WARN5`, `SYM`, `DSO`, `DEC`, `HEX`, `OCT`, `WARN5-NOT` define the observable contract for this source. The report treats those prefixes as the main integration boundary because they encode the expected symbols, headers, sections, relocations, disassembly, or diagnostics.

## Risks
The main risk is drift in exact ELF layout, symbol values, relocation records, dynamic tags, or diagnostic text expected by FileCheck.

## Test and Build Signals
A passing signal is successful execution of the lit `RUN:` pipeline and exact `FileCheck` matching for `WARN1`, `NOENTRY`, `WARN2`, `WARN3`, `WARN4`, `WARN5`, `SYM`, `DSO`, `DEC`, `HEX`, `OCT`, `WARN5-NOT`. The build signal is target-gated by `x86` and exercises `ld.lld`, `llvm-mc`, `llvm-readobj`. 
