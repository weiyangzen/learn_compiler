# Research: sources/llvm-project/bolt/test/RISCV/Inputs/plt-gnu-ld.yaml

## Purpose
- ELF YAML fixture used by BOLT tests to materialize a controlled object or executable image for plt-gnu-ld scenarios.
- In this subset it represents `RISCV BOLT lit coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Assembly labels/symbols: FileHeader, ProgramHeaders, Sections, Relocations, Entries, Symbols, DynamicSymbols.
- Assembler directives include ....
- Section references include ...
- Relocation tokens present: R_RISCV_RELATIVE, R_RISCV_64, R_RISCV_JUMP_SLOT, R_RISCV_NONE, R_RISCV_CALL, R_RISCV_RELAX, R_RISCV_GOT_HI20, R_RISCV_PCREL_LO12_I, R_RISCV_CALL_PLT, R_RISCV_PCREL_HI20, R_RISCV_BRANCH, R_RISCV_RVC_BRANCH, R_RISCV_32_PCREL, R_RISCV_ADD32, R_RISCV_SUB32.
- YAML top-level keys include FileHeader, ProgramHeaders, Sections, Symbols, DynamicSymbols.
- YAML named sections/symbol-like names include .interp, .dynsym, .dynstr, .rela.dyn, .rela.plt, .plt, .text, .rodata, .eh_frame_hdr, .eh_frame, .preinit_array, .init_array, .fini_array, .dynamic, .data, .tm_clone_table, .got, .bss.

## Control Flow
- There is no executable control flow in the YAML itself; yaml2obj-style consumers materialize the declared ELF header, sections, symbols, relocations, and dynamic metadata.

## Dependencies
- No direct external dependency is declared in this file; consumers inherit the BOLT lit environment.

## Integration Points
- Belongs to RISCV BOLT lit coverage.
- Acts as a reusable input fixture for tests outside this file rather than a standalone lit test.
- Touches BOLT relocation handling paths and object-format printing/rewriting logic.

## Risks
- Relocation assertions are sensitive to linker relaxation, code model, PIE mode, and target-specific relocation naming.
- YAML fixtures are brittle to schema changes in llvm-yaml/ELF fields and to exact section or symbol offsets.

## Test/Build Signals
- Source size: 830 lines, 27814 bytes.
- No local CHECK directives were found.
