# Research: sources/llvm-project/lld/test/ELF/emulation-aarch64.s

## Purpose
This report covers the listed LLD ELF lit assembly test for target emulation selection. It summarizes only this source file, including its RUN pipeline, FileCheck contracts, assembly inputs, and linker behavior under test.

## Important APIs and Data Structures
- Lit directives: 32 `RUN:` line(s); `REQUIRES` `aarch64`.
- Tool interfaces: `ld.lld`, `llvm-mc`, `llvm-readobj`, `FileCheck`, `not`.
- LLD command-line surface: `-m`.
- ELF/DWARF/relocation entities: none observed.
- Assembly data structures: sections none observed; symbols `_start`.

## Control Flow
The test flow begins with `llvm-mc -filetype=obj -triple=aarch64 %s -o %t.o`; then `ld.lld %t.o -o %t`; then `llvm-readobj --file-headers %t | FileCheck --check-prefixes=AARCH64,LE %s`; then `ld.lld -m aarch64linux %t.o -o %t1`; then `llvm-readobj --file-headers %t1 | FileCheck --check-prefixes=AARCH64,LE %s`. Later `RUN:` lines, when present, repeat the same fixture with alternate linker modes, object encodings, output inspections, or negative diagnostics. The assembly declarations provide the symbols, sections, relocations, or script fragments that `ld.lld` consumes before LLVM inspection tools compare the output.

## Dependencies
The file depends on LLVM lit substitutions (`%s`, `%t`, `%S`) and the tools named above. Feature gating is `REQUIRES: aarch64`. 

## Integration Points
This test integrates `ld.lld` command-line parsing, ELF target/writer behavior, assembler-produced object files, and LLVM read/objdump/dwarfdump checks. `FileCheck` prefixes `AARCH64`, `LE`, `BE`, `ERR_BE`, `ERR_LE`, `AARCH64-FBSD`, `AARCH64-NEXT`, `LE-NEXT`, `BE-NEXT`, `AARCH64-FBSD-NEXT` define the observable contract for this source. The report treats those prefixes as the main integration boundary because they encode the expected symbols, headers, sections, relocations, disassembly, or diagnostics.

## Risks
The main risk is drift in exact ELF layout, symbol values, relocation records, dynamic tags, or diagnostic text expected by FileCheck. Negative commands also require the intended failure status and stable diagnostics.

## Test and Build Signals
A passing signal is successful execution of the lit `RUN:` pipeline and exact `FileCheck` matching for `AARCH64`, `LE`, `BE`, `ERR_BE`, `ERR_LE`, `AARCH64-FBSD`, `AARCH64-NEXT`, `LE-NEXT`, `BE-NEXT`, `AARCH64-FBSD-NEXT`. The build signal is target-gated by `aarch64` and exercises `ld.lld`, `llvm-mc`, `llvm-readobj`, `not`. The file includes `not` negative paths, so failure output is part of the test surface. 
