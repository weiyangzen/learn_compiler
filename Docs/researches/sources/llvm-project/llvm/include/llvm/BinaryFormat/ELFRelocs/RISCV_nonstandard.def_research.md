# Research: sources/llvm-project/llvm/include/llvm/BinaryFormat/ELFRelocs/RISCV_nonstandard.def

Source group: `group-006166-c6251072b0b9`
Grouped report: `Docs/researches/groups/group-006166-c6251072b0b9_research.md`

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/ELFRelocs/RISCV_nonstandard.def`
Purpose: vendor-qualified mapping for nonstandard RISC-V relocation codes.

Important symbols/configuration: requires `ELF_RISCV_NONSTANDARD_RELOC`; entries currently cover Qualcomm, Andes, and CHERIoT vendor relocations. Comments explain that vendor name is expected from the associated `R_RISCV_VENDOR` relocation.

Dependencies: separate macro contract from the standard relocation files.

Integration role: supplements `RISCV.def` so parsers/printers can produce better names when vendor metadata is available.

Risks: mapping is explicitly not 1:1 with raw relocation values, so code that ignores vendor context can misidentify relocations.

Study notes: this file documents a two-key lookup model: relocation ID plus vendor symbol, not just relocation ID.
