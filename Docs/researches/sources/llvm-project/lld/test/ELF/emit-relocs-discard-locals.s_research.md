# Research: sources/llvm-project/lld/test/ELF/emit-relocs-discard-locals.s

## Purpose
This report covers the listed LLD ELF lit assembly test for local-symbol discard policy. It summarizes only this source file, including its RUN pipeline, FileCheck contracts, assembly inputs, and linker behavior under test.

## Important APIs and Data Structures
- Lit directives: 13 `RUN:` line(s); `REQUIRES` `x86`.
- Tool interfaces: `ld.lld`, `llvm-mc`, `llvm-readelf`, `llvm-readobj`, `FileCheck`.
- LLD command-line surface: `--emit-relocs`, `--discard-locals`, `--gc-sections`, `--discard-all`.
- ELF/DWARF/relocation entities: `R_X86_64_PLT32`.
- Assembly data structures: sections `text`, `gc`; symbols `_start`, `unused`, `used`, `unused_gc`.

## Control Flow
The test flow begins with `llvm-mc -filetype=obj -triple=x86_64 -save-temp-labels %s -o %t.o`; then `ld.lld --emit-relocs --discard-locals %t.o -o %tlocal`; then `llvm-readelf -s %tlocal | FileCheck --check-prefixes=DISCARD-LOCALS,DISCARD-LOCALS-NOGC %s`; then `llvm-readobj -r %tlocal | FileCheck --check-prefix=REL %s`; then `ld.lld --emit-relocs --discard-locals --gc-sections %t.o -o %tlocal.gc`. Later `RUN:` lines, when present, repeat the same fixture with alternate linker modes, object encodings, output inspections, or negative diagnostics. The assembly declarations provide the symbols, sections, relocations, or script fragments that `ld.lld` consumes before LLVM inspection tools compare the output.

## Dependencies
The file depends on LLVM lit substitutions (`%s`, `%t`, `%S`) and the tools named above. Feature gating is `REQUIRES: x86`. 

## Integration Points
This test integrates `ld.lld` command-line parsing, ELF target/writer behavior, assembler-produced object files, and LLVM read/objdump/dwarfdump checks. `FileCheck` prefixes `DISCARD-LOCALS`, `DISCARD-LOCALS-NOGC`, `REL`, `DISCARD-ALL`, `DISCARD-ALL-NOGC`, `DISCARD-LOCALS-NEXT`, `DISCARD-LOCALS-NOGC-NEXT`, `DISCARD-ALL-NEXT`, `DISCARD-ALL-NOGC-NEXT`, `REL-NEXT` define the observable contract for this source. The report treats those prefixes as the main integration boundary because they encode the expected symbols, headers, sections, relocations, disassembly, or diagnostics.

## Risks
The main risk is drift in exact ELF layout, symbol values, relocation records, dynamic tags, or diagnostic text expected by FileCheck.

## Test and Build Signals
A passing signal is successful execution of the lit `RUN:` pipeline and exact `FileCheck` matching for `DISCARD-LOCALS`, `DISCARD-LOCALS-NOGC`, `REL`, `DISCARD-ALL`, `DISCARD-ALL-NOGC`, `DISCARD-LOCALS-NEXT`, `DISCARD-LOCALS-NOGC-NEXT`, `DISCARD-ALL-NEXT`, `DISCARD-ALL-NOGC-NEXT`, `REL-NEXT`. The build signal is target-gated by `x86` and exercises `ld.lld`, `llvm-mc`, `llvm-readelf`, `llvm-readobj`. 
