# Research: sources/llvm-project/llvm/include/llvm/BinaryFormat/ELFRelocs/RISCV.def

Source group: `group-006166-c6251072b0b9`
Grouped report: `Docs/researches/groups/group-006166-c6251072b0b9_research.md`

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/ELFRelocs/RISCV.def`
Purpose: RISC-V standard relocation registry.

Important symbols/configuration: core dynamic/TLS relocations, branch/JAL/CALL, PC-relative HI20/LO12 families, add/sub/set relocations, relaxation/alignment, TLSDESC support, and a reserved/custom range from `R_RISCV_VENDOR` through `R_RISCV_CUSTOM255`.

Dependencies: only `ELF_RELOC`.

Integration role: primary standard relocation enum list; `ELF.h` pairs it with `RISCV_nonstandard.def` for vendor-aware decoding.

Risks: vendor/custom code ranges overlap semantically with `RISCV_nonstandard.def`; consumers using only raw enum values lose vendor context.

Study notes: the explicit custom range is the important design feature. Standard numbering alone is not enough for full RISC-V relocation interpretation.
