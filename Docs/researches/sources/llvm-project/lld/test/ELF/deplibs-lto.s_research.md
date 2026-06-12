# Research: sources/llvm-project/lld/test/ELF/deplibs-lto.s

## Purpose
This report covers the listed LLD ELF lit assembly test for .deplibs dependent-library handling. It summarizes only this source file, including its RUN pipeline, FileCheck contracts, assembly inputs, and linker behavior under test.

## Important APIs and Data Structures
- Lit directives: 8 `RUN:` line(s); `REQUIRES` `aarch64`.
- Tool interfaces: `ld.lld`, `llvm-mc`, `llvm-ar`, `llvm-as`, `FileCheck`, `split-file`, `not`, `rm`, `cd`.
- LLD command-line surface: none observed.
- ELF/DWARF/relocation entities: `@llvm_dependent_libraries`, `@a`.
- Assembly data structures: sections `".deplibs"`; symbols `foo`, `__aarch64_ldadd4_relax`.

## Control Flow
The test flow begins with `rm -rf %t && split-file %s %t && cd %t`; then `llvm-mc -filetype=obj -triple=aarch64 -o deplibs.o deplibs.s`; then `llvm-mc -filetype=obj -triple=aarch64 -o foo.o foo.s`; then `llvm-as -o lto.o lto.ll`; then `llvm-ar rc libdeplibs.a deplibs.o`. Later `RUN:` lines, when present, repeat the same fixture with alternate linker modes, object encodings, output inspections, or negative diagnostics. Embedded split-file inputs are present: `foo.s`, `deplibs.s`, `lto.ll`. The assembly declarations provide the symbols, sections, relocations, or script fragments that `ld.lld` consumes before LLVM inspection tools compare the output.

## Dependencies
The file depends on LLVM lit substitutions (`%s`, `%t`, `%S`) and the tools named above. Feature gating is `REQUIRES: aarch64`. In-file split inputs: `foo.s`, `deplibs.s`, `lto.ll`.

## Integration Points
This test integrates `ld.lld` command-line parsing, ELF target/writer behavior, assembler-produced object files, and LLVM read/objdump/dwarfdump checks. `FileCheck` prefixes `CHECK` define the observable contract for this source. The report treats those prefixes as the main integration boundary because they encode the expected symbols, headers, sections, relocations, disassembly, or diagnostics.

## Risks
The main risk is drift in exact ELF layout, symbol values, relocation records, dynamic tags, or diagnostic text expected by FileCheck. Negative commands also require the intended failure status and stable diagnostics.

## Test and Build Signals
A passing signal is successful execution of the lit `RUN:` pipeline and exact `FileCheck` matching for `CHECK`. The build signal is target-gated by `aarch64` and exercises `ld.lld`, `llvm-mc`, `llvm-ar`, `llvm-as`, `split-file`, `not`, `rm`, `cd`. The file includes `not` negative paths, so failure output is part of the test surface. 
