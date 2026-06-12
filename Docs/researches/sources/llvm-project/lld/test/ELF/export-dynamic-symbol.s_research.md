# Research: sources/llvm-project/lld/test/ELF/export-dynamic-symbol.s

## Purpose
This report covers the listed LLD ELF lit assembly test for dynamic ELF metadata emission. It summarizes only this source file, including its RUN pipeline, FileCheck contracts, assembly inputs, and linker behavior under test.

## Important APIs and Data Structures
- Lit directives: 40 `RUN:` line(s); `REQUIRES` `x86`; `UNSUPPORTED` `system-windows`.
- Tool interfaces: `ld.lld`, `llvm-mc`, `llvm-readelf`, `llvm-objdump`, `llvm-ar`, `FileCheck`, `split-file`, `rm`, `cd`, `llvm-nm`.
- LLD command-line surface: `-pie`, `--export-dynamic-symbol`, `--export-dynamic-symbol-list`, `--export-dynamic`, `-shared`, `-Bsymbolic`, `--dynamic-list`, `--fatal-warnings`.
- ELF/DWARF/relocation entities: `@function`.
- Assembly data structures: sections `.data`; symbols `_start`, `foo`, `qux`.

## Control Flow
The test flow begins with `rm -rf %t && split-file %s %t && cd %t`; then `llvm-mc -filetype=obj -triple=x86_64 a.s -o %t.o`; then `ld.lld -pie --export-dynamic-symbol foo --export-dynamic-symbol qux %t.o -o out`; then `llvm-nm -D -p out | FileCheck %s`; then `echo '{ foo; };' > %t1.list`. Later `RUN:` lines, when present, repeat the same fixture with alternate linker modes, object encodings, output inspections, or negative diagnostics. Embedded split-file inputs are present: `a.s`, `hidden.s`, `hidden.list`. The assembly declarations provide the symbols, sections, relocations, or script fragments that `ld.lld` consumes before LLVM inspection tools compare the output.

## Dependencies
The file depends on LLVM lit substitutions (`%s`, `%t`, `%S`) and the tools named above. Feature gating is `REQUIRES: x86`. Unsupported conditions: system-windows. In-file split inputs: `a.s`, `hidden.s`, `hidden.list`.

## Integration Points
This test integrates `ld.lld` command-line parsing, ELF target/writer behavior, assembler-produced object files, and LLVM read/objdump/dwarfdump checks. `FileCheck` prefixes `CHECK`, `START`, `PLT2`, `NOPLT`, `PLT1`, `HIDDEN`, `FIXME`, `CHECK-NOT`, `HIDDEN-NEXT`, `NOPLT-NOT` define the observable contract for this source. The report treats those prefixes as the main integration boundary because they encode the expected symbols, headers, sections, relocations, disassembly, or diagnostics.

## Risks
The main risk is drift in exact ELF layout, symbol values, relocation records, dynamic tags, or diagnostic text expected by FileCheck. Dynamic-linking cases are sensitive to visibility, tag ordering, and GOT/PLT relocation policy.

## Test and Build Signals
A passing signal is successful execution of the lit `RUN:` pipeline and exact `FileCheck` matching for `CHECK`, `START`, `PLT2`, `NOPLT`, `PLT1`, `HIDDEN`, `FIXME`, `CHECK-NOT`, `HIDDEN-NEXT`, `NOPLT-NOT`. The build signal is target-gated by `x86` and exercises `ld.lld`, `llvm-mc`, `llvm-readelf`, `llvm-objdump`, `llvm-ar`, `split-file`, `rm`, `cd`, `llvm-nm`. 
