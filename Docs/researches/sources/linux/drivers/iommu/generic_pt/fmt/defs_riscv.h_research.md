# Research: sources/linux/drivers/iommu/generic_pt/fmt/defs_riscv.h

## Purpose
This header provides RISC-V page-table entry, address, and write-attribute types for the generic page-table template.

## Important APIs/Data Structures
`pt_riscv_entry_t` is `u32` when `PT_RISCV_32BIT` is defined and `u64` otherwise. `pt_vaddr_t` follows the entry width, while `pt_oaddr_t` remains `u64`. `struct riscvpt_write_attrs` stores descriptor bits and GFP allocation flags, and `pt_write_attrs` aliases it into the generic contract.

## Control Flow
There is no executable flow. Compile-time conditionals choose 32-bit or 64-bit naming and entry width before the RISC-V format and generic core are expanded.

## Dependencies
It includes generic page-table common declarations and Linux types. It must be included before `pt_defs.h` so generic helper macros use the correct VA and OA types.

## Integration Points
`riscv.h` consumes these definitions, and `iommu_riscv64.c` instantiates the 64-bit path via `PT_FMT_VARIANT 64`. The generic IOMMU template uses `descriptor_bits` and `gfp` during mapping and allocation.

## Risks
The 32-bit conditional is present even though the listed instantiation is RISC-V 64. Wrong compile-time variant selection would alter VA width and PTE access size throughout the template.

## Test/Build Signals
Successful RISC-V format compilation validates type compatibility. KUnit configurations exercise Sv39, Sv48, Sv57, and optional Svnapot support for the 64-bit instantiation.
