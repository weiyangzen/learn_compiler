# Research: sources/llvm-project/lld/test/ELF/eh-frame-invalid-fde-encoding.s

## Purpose
This report covers the listed LLD ELF lit assembly test for .eh_frame parsing and relocation. It summarizes only this source file, including its RUN pipeline, FileCheck contracts, assembly inputs, and linker behavior under test.

## Important APIs and Data Structures
- Lit directives: 13 `RUN:` line(s); `REQUIRES` `x86`.
- Tool interfaces: `ld.lld`, `llvm-mc`, `FileCheck`, `split-file`, `not`, `rm`, `cd`.
- LLD command-line surface: `--eh-frame-hdr`, `--noinhibit-exec`.
- ELF/DWARF/relocation entities: `DW_EH_PE_aligned`, `@unwind`.
- Assembly data structures: sections `.eh_frame`; symbols none observed.

## Control Flow
The test flow begins with `rm -rf %t && split-file %s %t && cd %t`; then `llvm-mc -filetype=obj -triple=x86_64 unknown-aug.s -o unknown-aug.o`; then `llvm-mc -filetype=obj -triple=x86_64 corrupted.s -o corrupted.o`; then `llvm-mc -filetype=obj -triple=x86_64 unknown-fde-encoding.s -o unknown-fde-encoding.o`; then `llvm-mc -filetype=obj -triple=x86_64 aligned-encoding.s -o aligned-encoding.o`. Later `RUN:` lines, when present, repeat the same fixture with alternate linker modes, object encodings, output inspections, or negative diagnostics. Embedded split-file inputs are present: `unknown-aug.s`, `corrupted.s`, `unknown-fde-encoding.s`, `aligned-encoding.s`, `unknown-size-encoding.s`. The assembly declarations provide the symbols, sections, relocations, or script fragments that `ld.lld` consumes before LLVM inspection tools compare the output.

## Dependencies
The file depends on LLVM lit substitutions (`%s`, `%t`, `%S`) and the tools named above. Feature gating is `REQUIRES: x86`. In-file split inputs: `unknown-aug.s`, `corrupted.s`, `unknown-fde-encoding.s`, `aligned-encoding.s`, `unknown-size-encoding.s`.

## Integration Points
This test integrates `ld.lld` command-line parsing, ELF target/writer behavior, assembler-produced object files, and LLVM read/objdump/dwarfdump checks. `FileCheck` prefixes `UNKNOWN-AUG`, `CORRUPTED`, `UNKNOWN-FDE`, `ALIGNED`, `UNKNOWN-SIZE`, `UNKNOWN-FDE-NEXT` define the observable contract for this source. The report treats those prefixes as the main integration boundary because they encode the expected symbols, headers, sections, relocations, disassembly, or diagnostics.

## Risks
The main risk is drift in exact ELF layout, symbol values, relocation records, dynamic tags, or diagnostic text expected by FileCheck. EH-frame cases are especially sensitive to CIE/FDE encodings and addends. Negative commands also require the intended failure status and stable diagnostics.

## Test and Build Signals
A passing signal is successful execution of the lit `RUN:` pipeline and exact `FileCheck` matching for `UNKNOWN-AUG`, `CORRUPTED`, `UNKNOWN-FDE`, `ALIGNED`, `UNKNOWN-SIZE`, `UNKNOWN-FDE-NEXT`. The build signal is target-gated by `x86` and exercises `ld.lld`, `llvm-mc`, `split-file`, `not`, `rm`, `cd`. The file includes `not` negative paths, so failure output is part of the test surface. 
