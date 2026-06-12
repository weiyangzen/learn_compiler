# Research: sources/llvm-project/lld/test/ELF/dynamic-list-preempt.s

## Purpose
This report covers the listed LLD ELF lit assembly test for dynamic-list scripts and preemption. It summarizes only this source file, including its RUN pipeline, FileCheck contracts, assembly inputs, and linker behavior under test.

## Important APIs and Data Structures
- Lit directives: 10 `RUN:` line(s); `REQUIRES` `x86`.
- Tool interfaces: `ld.lld`, `llvm-mc`, `llvm-readobj`, `FileCheck`.
- LLD command-line surface: `--hash-style`, `-shared`.
- ELF/DWARF/relocation entities: `R_X86_64_JUMP_SLOT`.
- Assembly data structures: sections none observed; symbols `foo`, `bar`, `baz`, `zed`.

## Control Flow
The test flow begins with `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t.o`; then `echo "{ foo; zed; };" > %t.list`; then `echo "{ global: foo; bar; local: *; };" > %t.vers`; then `ld.lld --hash-style=sysv -fatal-warnings -dynamic-list %t.list -version-script %t.vers -shared %t.o -o %t.so`; then `llvm-readobj -r %t.so | FileCheck --check-prefix=RELOCS %s`. Later `RUN:` lines, when present, repeat the same fixture with alternate linker modes, object encodings, output inspections, or negative diagnostics. The assembly declarations provide the symbols, sections, relocations, or script fragments that `ld.lld` consumes before LLVM inspection tools compare the output.

## Dependencies
The file depends on LLVM lit substitutions (`%s`, `%t`, `%S`) and the tools named above. Feature gating is `REQUIRES: x86`. 

## Integration Points
This test integrates `ld.lld` command-line parsing, ELF target/writer behavior, assembler-produced object files, and LLVM read/objdump/dwarfdump checks. `FileCheck` prefixes `RELOCS`, `DYNSYMS`, `RELOCS-NEXT`, `DYNSYMS-NEXT` define the observable contract for this source. The report treats those prefixes as the main integration boundary because they encode the expected symbols, headers, sections, relocations, disassembly, or diagnostics.

## Risks
The main risk is drift in exact ELF layout, symbol values, relocation records, dynamic tags, or diagnostic text expected by FileCheck. Dynamic-linking cases are sensitive to visibility, tag ordering, and GOT/PLT relocation policy.

## Test and Build Signals
A passing signal is successful execution of the lit `RUN:` pipeline and exact `FileCheck` matching for `RELOCS`, `DYNSYMS`, `RELOCS-NEXT`, `DYNSYMS-NEXT`. The build signal is target-gated by `x86` and exercises `ld.lld`, `llvm-mc`, `llvm-readobj`. 
