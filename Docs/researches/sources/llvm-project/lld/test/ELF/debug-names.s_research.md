# Research: sources/llvm-project/lld/test/ELF/debug-names.s

## Purpose
This report covers the listed LLD ELF lit assembly test for DWARF v5 .debug_names index generation and merging. It summarizes only this source file, including its RUN pipeline, FileCheck contracts, assembly inputs, and linker behavior under test.

## Important APIs and Data Structures
- Lit directives: 16 `RUN:` line(s); `REQUIRES` `x86`.
- Tool interfaces: `ld.lld`, `llvm-mc`, `llvm-readelf`, `llvm-dwarfdump`, `llvm-objcopy`, `FileCheck`, `split-file`, `rm`, `cd`.
- LLD command-line surface: `--debug-names`, `--no-debug-names`, `-r`, `--compress-debug-sections`.
- ELF/DWARF/relocation entities: `DW_TAG_structure_type`, `DW_IDX_die_offset`, `DW_FORM_ref4`, `DW_IDX_parent`, `DW_FORM_flag_present`, `DW_IDX_compile_unit`, `DW_FORM_data1`, `DW_TAG_subprogram`, `DW_TAG_base_type`, `@function`, `@_Z2f12t1`, `@progbits`, `@main`.
- Assembly data structures: sections `.debug_abbrev`, `.debug_info`, `.debug_str_offsets`, `.debug_str`, `.debug_names`, `".note.GNU-stack"`, `.debug_line`, `.text`; symbols `_Z2f12t1`, `main`.

## Control Flow
The test flow begins with `rm -rf %t && split-file %s %t && cd %t`; then `llvm-mc -filetype=obj -triple=x86_64 --crel a.s -o a.o`; then `llvm-mc -filetype=obj -triple=x86_64 b.s -o b.o`; then `ld.lld --debug-names --no-debug-names a.o b.o -o out0`; then `llvm-readelf -SW out0 | FileCheck %s --check-prefix=NO_MERGE`. Later `RUN:` lines, when present, repeat the same fixture with alternate linker modes, object encodings, output inspections, or negative diagnostics. Embedded split-file inputs are present: `a.s`, `b.s`. The assembly declarations provide the symbols, sections, relocations, or script fragments that `ld.lld` consumes before LLVM inspection tools compare the output.

## Dependencies
The file depends on LLVM lit substitutions (`%s`, `%t`, `%S`) and the tools named above. Feature gating is `REQUIRES: x86`. In-file split inputs: `a.s`, `b.s`.

## Integration Points
This test integrates `ld.lld` command-line parsing, ELF target/writer behavior, assembler-produced object files, and LLVM read/objdump/dwarfdump checks. `FileCheck` prefixes `NO_MERGE`, `DWARF`, `READELF`, `READELF-ZLIB`, `DWARF-NEXT` define the observable contract for this source. The report treats those prefixes as the main integration boundary because they encode the expected symbols, headers, sections, relocations, disassembly, or diagnostics.

## Risks
The main risk is drift in exact ELF layout, symbol values, relocation records, dynamic tags, or diagnostic text expected by FileCheck.

## Test and Build Signals
A passing signal is successful execution of the lit `RUN:` pipeline and exact `FileCheck` matching for `NO_MERGE`, `DWARF`, `READELF`, `READELF-ZLIB`, `DWARF-NEXT`. The build signal is target-gated by `x86` and exercises `ld.lld`, `llvm-mc`, `llvm-readelf`, `llvm-dwarfdump`, `llvm-objcopy`, `split-file`, `rm`, `cd`. The file uses `--crel`, adding compact relocation input coverage. Conditional lit `%if` blocks make part of the signal depend on optional feature availability. 
