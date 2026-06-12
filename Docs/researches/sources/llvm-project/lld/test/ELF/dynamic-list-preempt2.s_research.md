# Research: sources/llvm-project/lld/test/ELF/dynamic-list-preempt2.s

## Purpose
This report covers the listed LLD ELF lit assembly test for dynamic-list scripts and preemption. It summarizes only this source file, including its RUN pipeline, FileCheck contracts, assembly inputs, and linker behavior under test.

## Important APIs and Data Structures
- Lit directives: 6 `RUN:` line(s); `REQUIRES` `x86`.
- Tool interfaces: `ld.lld`, `llvm-mc`, `llvm-readelf`, `llvm-readobj`, `FileCheck`.
- LLD command-line surface: `-shared`, `--dynamic-list`.
- ELF/DWARF/relocation entities: `R_X86_64_JUMP_SLOT`.
- Assembly data structures: sections none observed; symbols `foo`, `bar`.

## Control Flow
The test flow begins with `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o`; then `ld.lld %t.o -shared -soname=t.so -o %t.so`; then `echo '{ foo; };' > %t.list`; then `ld.lld %t.o %t.so -shared --dynamic-list %t.list -o %t`; then `llvm-readelf --dyn-syms %t | FileCheck --check-prefix=SYM %s`. Later `RUN:` lines, when present, repeat the same fixture with alternate linker modes, object encodings, output inspections, or negative diagnostics. The assembly declarations provide the symbols, sections, relocations, or script fragments that `ld.lld` consumes before LLVM inspection tools compare the output.

## Dependencies
The file depends on LLVM lit substitutions (`%s`, `%t`, `%S`) and the tools named above. Feature gating is `REQUIRES: x86`. 

## Integration Points
This test integrates `ld.lld` command-line parsing, ELF target/writer behavior, assembler-produced object files, and LLVM read/objdump/dwarfdump checks. `FileCheck` prefixes `SYM`, `REL`, `SYM-DAG`, `REL-NEXT` define the observable contract for this source. The report treats those prefixes as the main integration boundary because they encode the expected symbols, headers, sections, relocations, disassembly, or diagnostics.

## Risks
The main risk is drift in exact ELF layout, symbol values, relocation records, dynamic tags, or diagnostic text expected by FileCheck. Dynamic-linking cases are sensitive to visibility, tag ordering, and GOT/PLT relocation policy.

## Test and Build Signals
A passing signal is successful execution of the lit `RUN:` pipeline and exact `FileCheck` matching for `SYM`, `REL`, `SYM-DAG`, `REL-NEXT`. The build signal is target-gated by `x86` and exercises `ld.lld`, `llvm-mc`, `llvm-readelf`, `llvm-readobj`. 
