# Research: sources/llvm-project/lld/test/ELF/eh-frame-nonzero-offset-aarch64.s

## Purpose
This report covers the listed LLD ELF lit assembly test for .eh_frame parsing and relocation. It summarizes only this source file, including its RUN pipeline, FileCheck contracts, assembly inputs, and linker behavior under test.

## Important APIs and Data Structures
- Lit directives: 6 `RUN:` line(s); `REQUIRES` `aarch64`.
- Tool interfaces: `ld.lld`, `llvm-mc`, `llvm-readelf`, `FileCheck`, `split-file`, `rm`, `cd`.
- LLD command-line surface: none observed.
- ELF/DWARF/relocation entities: none observed.
- Assembly data structures: sections `.text.01`, `.text`; symbols `f1`.

## Control Flow
The test flow begins with `rm -rf %t && split-file %s %t && cd %t`; then `llvm-mc -filetype=obj -triple=aarch64 a.s -o a.o`; then `ld.lld a.o -T eh-frame-non-zero-offset.t -o non-zero`; then `llvm-readelf --program-headers --unwind --symbols -x .eh_frame non-zero | FileCheck --check-prefix=NONZERO %s`; then `ld.lld a.o -T eh-frame-zero-offset.t -o zero`. Later `RUN:` lines, when present, repeat the same fixture with alternate linker modes, object encodings, output inspections, or negative diagnostics. Embedded split-file inputs are present: `eh-frame-non-zero-offset.t`, `eh-frame-zero-offset.t`, `a.s`. The assembly declarations provide the symbols, sections, relocations, or script fragments that `ld.lld` consumes before LLVM inspection tools compare the output.

## Dependencies
The file depends on LLVM lit substitutions (`%s`, `%t`, `%S`) and the tools named above. Feature gating is `REQUIRES: aarch64`. In-file split inputs: `eh-frame-non-zero-offset.t`, `eh-frame-zero-offset.t`, `a.s`.

## Integration Points
This test integrates `ld.lld` command-line parsing, ELF target/writer behavior, assembler-produced object files, and LLVM read/objdump/dwarfdump checks. `FileCheck` prefixes `NONZERO`, `ZERO`, `NONZERO-NEXT`, `ZERO-NEXT` define the observable contract for this source. The report treats those prefixes as the main integration boundary because they encode the expected symbols, headers, sections, relocations, disassembly, or diagnostics.

## Risks
The main risk is drift in exact ELF layout, symbol values, relocation records, dynamic tags, or diagnostic text expected by FileCheck. EH-frame cases are especially sensitive to CIE/FDE encodings and addends.

## Test and Build Signals
A passing signal is successful execution of the lit `RUN:` pipeline and exact `FileCheck` matching for `NONZERO`, `ZERO`, `NONZERO-NEXT`, `ZERO-NEXT`. The build signal is target-gated by `aarch64` and exercises `ld.lld`, `llvm-mc`, `llvm-readelf`, `split-file`, `rm`, `cd`. 
