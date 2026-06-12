# Research: sources/llvm-project/lld/test/ELF/gc-sections-with-provide.s

## Purpose
This report covers the listed LLD ELF lit assembly test for --gc-sections retention and removal. It summarizes only this source file, including its RUN pipeline, FileCheck contracts, assembly inputs, and linker behavior under test.

## Important APIs and Data Structures
- Lit directives: 6 `RUN:` line(s); `REQUIRES` `x86`.
- Tool interfaces: `ld.lld`, `llvm-mc`, `FileCheck`, `split-file`, `rm`, `cd`, `llvm-nm`.
- LLD command-line surface: `--gc-sections`, `--print-gc-sections`.
- ELF/DWARF/relocation entities: `@progbits`.
- Assembly data structures: sections `.text.foo`, `.text.bar`, `.text.baz`; symbols `_start`, `bar`, `baz`, `foo`.

## Control Flow
The test flow begins with `rm -rf %t && split-file %s %t && cd %t`; then `llvm-mc -filetype=obj -triple=x86_64 a.s -o a.o`; then `ld.lld -o a_nogc a.o -T script.t`; then `llvm-nm a_nogc | FileCheck -check-prefix=NOGC %s`; then `ld.lld -o a_gc a.o --gc-sections --print-gc-sections -T script.t | FileCheck --check-prefix=GC_LINK %s`. Later `RUN:` lines, when present, repeat the same fixture with alternate linker modes, object encodings, output inspections, or negative diagnostics. Embedded split-file inputs are present: `a.s`, `script.t`. The assembly declarations provide the symbols, sections, relocations, or script fragments that `ld.lld` consumes before LLVM inspection tools compare the output.

## Dependencies
The file depends on LLVM lit substitutions (`%s`, `%t`, `%S`) and the tools named above. Feature gating is `REQUIRES: x86`. In-file split inputs: `a.s`, `script.t`.

## Integration Points
This test integrates `ld.lld` command-line parsing, ELF target/writer behavior, assembler-produced object files, and LLVM read/objdump/dwarfdump checks. `FileCheck` prefixes `NOGC`, `GC_LINK`, `GC`, `NOGC-NOT`, `GC-NOT` define the observable contract for this source. The report treats those prefixes as the main integration boundary because they encode the expected symbols, headers, sections, relocations, disassembly, or diagnostics.

## Risks
The main risk is drift in exact ELF layout, symbol values, relocation records, dynamic tags, or diagnostic text expected by FileCheck. Section-GC cases are sensitive to root-set and relocation-graph changes.

## Test and Build Signals
A passing signal is successful execution of the lit `RUN:` pipeline and exact `FileCheck` matching for `NOGC`, `GC_LINK`, `GC`, `NOGC-NOT`, `GC-NOT`. The build signal is target-gated by `x86` and exercises `ld.lld`, `llvm-mc`, `split-file`, `rm`, `cd`, `llvm-nm`. 
