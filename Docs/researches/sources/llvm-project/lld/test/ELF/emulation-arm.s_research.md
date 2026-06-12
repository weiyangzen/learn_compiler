# Research: sources/llvm-project/lld/test/ELF/emulation-arm.s

## Purpose
This report covers the listed LLD ELF lit assembly test for target emulation selection. It summarizes only this source file, including its RUN pipeline, FileCheck contracts, assembly inputs, and linker behavior under test.

## Important APIs and Data Structures
- Lit directives: 16 `RUN:` line(s); `REQUIRES` `arm`.
- Tool interfaces: `ld.lld`, `llvm-mc`, `llvm-readobj`, `FileCheck`.
- LLD command-line surface: `-m`, `--be8`.
- ELF/DWARF/relocation entities: none observed.
- Assembly data structures: sections none observed; symbols `_start`.

## Control Flow
The test flow begins with `llvm-mc -filetype=obj -triple=armv7-unknown-linux %s -o %tarm`; then `ld.lld -m armelf %tarm -o %t2arm`; then `llvm-readobj --file-headers %t2arm | FileCheck --check-prefix=ARM %s`; then `ld.lld -m armelf_linux_eabi %tarm -o %t3arm`; then `llvm-readobj --file-headers %t3arm | FileCheck --check-prefix=ARM %s`. Later `RUN:` lines, when present, repeat the same fixture with alternate linker modes, object encodings, output inspections, or negative diagnostics. The assembly declarations provide the symbols, sections, relocations, or script fragments that `ld.lld` consumes before LLVM inspection tools compare the output.

## Dependencies
The file depends on LLVM lit substitutions (`%s`, `%t`, `%S`) and the tools named above. Feature gating is `REQUIRES: arm`. 

## Integration Points
This test integrates `ld.lld` command-line parsing, ELF target/writer behavior, assembler-produced object files, and LLVM read/objdump/dwarfdump checks. `FileCheck` prefixes `ARM`, `ARMEB`, `BE8`, `ARMEB8`, `ARM-NEXT`, `ARMEB-NEXT`, `BE8-NOT`, `ARMEB8-NEXT` define the observable contract for this source. The report treats those prefixes as the main integration boundary because they encode the expected symbols, headers, sections, relocations, disassembly, or diagnostics.

## Risks
The main risk is drift in exact ELF layout, symbol values, relocation records, dynamic tags, or diagnostic text expected by FileCheck.

## Test and Build Signals
A passing signal is successful execution of the lit `RUN:` pipeline and exact `FileCheck` matching for `ARM`, `ARMEB`, `BE8`, `ARMEB8`, `ARM-NEXT`, `ARMEB-NEXT`, `BE8-NOT`, `ARMEB8-NEXT`. The build signal is target-gated by `arm` and exercises `ld.lld`, `llvm-mc`, `llvm-readobj`. 
