# Research: sources/llvm-project/lld/test/ELF/eh-frame-hdr-sdata8.s

## Purpose
This report covers the listed LLD ELF lit assembly test for .eh_frame_hdr generation. It summarizes only this source file, including its RUN pipeline, FileCheck contracts, assembly inputs, and linker behavior under test.

## Important APIs and Data Structures
- Lit directives: 10 `RUN:` line(s); `REQUIRES` `x86 && llvm-64-bits`.
- Tool interfaces: `ld.lld`, `llvm-mc`, `llvm-objdump`, `FileCheck`, `split-file`, `not`, `rm`, `cd`.
- LLD command-line surface: `--eh-frame-hdr`, `-pie`, `-z`.
- ELF/DWARF/relocation entities: `PT_LOAD`, `DW_EH_PE_sdata8`, `DW_EH_PE_sdata4`, `@unwind`.
- Assembly data structures: sections `.data.1`, `.eh_frame`, `.text`, `.data`; symbols `_start`.

## Control Flow
The test flow begins with `rm -rf %t && split-file %s %t && cd %t`; then `llvm-mc -filetype=obj -triple=x86_64 a.s --large-code-model -o a.o`; then `llvm-mc -filetype=obj -triple=x86_64 bad.s -o bad.o`; then `ld.lld --eh-frame-hdr -T 1.lds a.o -o out1`; then `llvm-objdump -s -j .eh_frame_hdr out1 | FileCheck %s --check-prefix=CHECK1`. Later `RUN:` lines, when present, repeat the same fixture with alternate linker modes, object encodings, output inspections, or negative diagnostics. Embedded split-file inputs are present: `a.s`, `1.lds`, `2.lds`, `3.lds`, `bad.s`. The assembly declarations provide the symbols, sections, relocations, or script fragments that `ld.lld` consumes before LLVM inspection tools compare the output.

## Dependencies
The file depends on LLVM lit substitutions (`%s`, `%t`, `%S`) and the tools named above. Feature gating is `REQUIRES: x86 && llvm-64-bits`. In-file split inputs: `a.s`, `1.lds`, `2.lds`, `3.lds`, `bad.s`.

## Integration Points
This test integrates `ld.lld` command-line parsing, ELF target/writer behavior, assembler-produced object files, and LLVM read/objdump/dwarfdump checks. `FileCheck` prefixes `CHECK1`, `CHECK2`, `CHECK3`, `ERR`, `CHECK1-NEXT`, `CHECK1-EMPTY`, `CHECK2-NEXT`, `CHECK2-EMPTY`, `CHECK3-NEXT` define the observable contract for this source. The report treats those prefixes as the main integration boundary because they encode the expected symbols, headers, sections, relocations, disassembly, or diagnostics.

## Risks
The main risk is drift in exact ELF layout, symbol values, relocation records, dynamic tags, or diagnostic text expected by FileCheck. EH-frame cases are especially sensitive to CIE/FDE encodings and addends. Negative commands also require the intended failure status and stable diagnostics.

## Test and Build Signals
A passing signal is successful execution of the lit `RUN:` pipeline and exact `FileCheck` matching for `CHECK1`, `CHECK2`, `CHECK3`, `ERR`, `CHECK1-NEXT`, `CHECK1-EMPTY`, `CHECK2-NEXT`, `CHECK2-EMPTY`, `CHECK3-NEXT`. The build signal is target-gated by `x86 && llvm-64-bits` and exercises `ld.lld`, `llvm-mc`, `llvm-objdump`, `split-file`, `not`, `rm`, `cd`. The file includes `not` negative paths, so failure output is part of the test surface. 
