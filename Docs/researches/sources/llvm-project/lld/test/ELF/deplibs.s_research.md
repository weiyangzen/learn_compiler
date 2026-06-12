# Research: sources/llvm-project/lld/test/ELF/deplibs.s

## Purpose
This report covers the listed LLD ELF lit assembly test for .deplibs dependent-library handling. It summarizes only this source file, including its RUN pipeline, FileCheck contracts, assembly inputs, and linker behavior under test.

## Important APIs and Data Structures
- Lit directives: 30 `RUN:` line(s); `REQUIRES` `x86`.
- Tool interfaces: `ld.lld`, `llvm-mc`, `llvm-ar`, `FileCheck`, `not`, `rm`, `mkdir`, `cd`, `touch`.
- LLD command-line surface: `--no-dependent-libraries`, `-r`, `-L`, `--trace`.
- ELF/DWARF/relocation entities: `@llvm_dependent_libraries`.
- Assembly data structures: sections `".deplibs"`; symbols none observed.

## Control Flow
The test flow begins with `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o`; then `echo ".global foo; foo:" | \`; then `llvm-mc -filetype=obj -triple=x86_64 - -o %tfoo.o`; then `rm -rf %t.dir %t.cwd`; then `mkdir -p %t.dir`. Later `RUN:` lines, when present, repeat the same fixture with alternate linker modes, object encodings, output inspections, or negative diagnostics. The assembly declarations provide the symbols, sections, relocations, or script fragments that `ld.lld` consumes before LLVM inspection tools compare the output.

## Dependencies
The file depends on LLVM lit substitutions (`%s`, `%t`, `%S`) and the tools named above. Feature gating is `REQUIRES: x86`. 

## Integration Points
This test integrates `ld.lld` command-line parsing, ELF target/writer behavior, assembler-produced object files, and LLVM read/objdump/dwarfdump checks. `FileCheck` prefixes `LIBA-DIR`, `PLAIN-DIR`, `CWD`, `MISSING`, `MISSING-NEXT`, `IGNORE`, `MINUSR`, `MINUSR-NEXT`, `MINUSR-NOT`, `CMDLINE`, `CMDLINE-NEXT`, `LIBA-DIR-NEXT`, `PLAIN-DIR-NEXT`, `CWD-NEXT` define the observable contract for this source. The report treats those prefixes as the main integration boundary because they encode the expected symbols, headers, sections, relocations, disassembly, or diagnostics.

## Risks
The main risk is drift in exact ELF layout, symbol values, relocation records, dynamic tags, or diagnostic text expected by FileCheck. Negative commands also require the intended failure status and stable diagnostics.

## Test and Build Signals
A passing signal is successful execution of the lit `RUN:` pipeline and exact `FileCheck` matching for `LIBA-DIR`, `PLAIN-DIR`, `CWD`, `MISSING`, `MISSING-NEXT`, `IGNORE`, `MINUSR`, `MINUSR-NEXT`, `MINUSR-NOT`, `CMDLINE`, `CMDLINE-NEXT`, `LIBA-DIR-NEXT`, `PLAIN-DIR-NEXT`, `CWD-NEXT`. The build signal is target-gated by `x86` and exercises `ld.lld`, `llvm-mc`, `llvm-ar`, `not`, `rm`, `mkdir`, `cd`, `touch`. The file includes `not` negative paths, so failure output is part of the test surface. 
