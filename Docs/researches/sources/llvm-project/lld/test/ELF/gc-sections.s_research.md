# Research: sources/llvm-project/lld/test/ELF/gc-sections.s

## Purpose
This report covers the listed LLD ELF lit assembly test for --gc-sections retention and removal. It summarizes only this source file, including its RUN pipeline, FileCheck contracts, assembly inputs, and linker behavior under test.

## Important APIs and Data Structures
- Lit directives: 12 `RUN:` line(s); `REQUIRES` `x86`.
- Tool interfaces: `ld.lld`, `llvm-mc`, `llvm-readobj`, `FileCheck`.
- LLD command-line surface: `--gc-sections`, `--print-gc-sections`, `-pie`, `--export-dynamic`.
- ELF/DWARF/relocation entities: `@progbits`, `@nobits`, `@fini_array`, `@preinit_array`, `@unwind`.
- Assembly data structures: sections `.text.a`, `.text.b`, `.text.c`, `.text.d`, `.text.x`, `.text.y`, `.tbss.e`, `.tbss.f`, `.tdata.g`, `.tdata.h`, `.ctors`, `.dtors`, and 12 more; symbols `_start`, `d`, `a`, `b`, `c`, `e`, `f`, `g`, `h`, `x`, `y`.

## Control Flow
The test flow begins with `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t`; then `ld.lld %t -o %t2`; then `llvm-readobj --sections --symbols %t2 | FileCheck -check-prefix=NOGC %s`; then `ld.lld --gc-sections --print-gc-sections %t -o %t2 | FileCheck --check-prefix=GC1-DISCARD %s`; then `llvm-readobj --sections --symbols %t2 | FileCheck -check-prefix=GC1 %s`. Later `RUN:` lines, when present, repeat the same fixture with alternate linker modes, object encodings, output inspections, or negative diagnostics. The assembly declarations provide the symbols, sections, relocations, or script fragments that `ld.lld` consumes before LLVM inspection tools compare the output.

## Dependencies
The file depends on LLVM lit substitutions (`%s`, `%t`, `%S`) and the tools named above. Feature gating is `REQUIRES: x86`. 

## Integration Points
This test integrates `ld.lld` command-line parsing, ELF target/writer behavior, assembler-produced object files, and LLVM read/objdump/dwarfdump checks. `FileCheck` prefixes `NOGC`, `GC1-DISCARD`, `GC1`, `GC2`, `GC1-DISCARD-NEXT`, `GC1-DISCARD-EMPTY`, `GC1-NOT`, `GC2-NOT` define the observable contract for this source. The report treats those prefixes as the main integration boundary because they encode the expected symbols, headers, sections, relocations, disassembly, or diagnostics.

## Risks
The main risk is drift in exact ELF layout, symbol values, relocation records, dynamic tags, or diagnostic text expected by FileCheck. Section-GC cases are sensitive to root-set and relocation-graph changes.

## Test and Build Signals
A passing signal is successful execution of the lit `RUN:` pipeline and exact `FileCheck` matching for `NOGC`, `GC1-DISCARD`, `GC1`, `GC2`, `GC1-DISCARD-NEXT`, `GC1-DISCARD-EMPTY`, `GC1-NOT`, `GC2-NOT`. The build signal is target-gated by `x86` and exercises `ld.lld`, `llvm-mc`, `llvm-readobj`. The file uses `--crel`, adding compact relocation input coverage. 
