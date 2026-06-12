# Research: sources/linux/drivers/iommu/generic_pt/fmt/riscv.h

## Purpose
This header implements the generic page-table format contract for RISC-V page tables, including Sv39/Sv48/Sv57 64-bit modes and optional Svnapot 64 KiB contiguous mappings.

## Important APIs/Data Structures
It defines PTE bits such as `RISCVPT_V`, `RISCVPT_R/W/X`, `RISCVPT_A`, `RISCVPT_D`, `RISCVPT_N`, `RISCVPT_PBMT`, and PPN masks. Generic contract functions include `riscvpt_table_pa()`, `riscvpt_entry_oa()`, `riscvpt_load_entry_raw()`, `riscvpt_install_leaf_entry()`, `riscvpt_install_table()`, `riscvpt_iommu_set_prot()`, `riscvpt_iommu_fmt_init()`, and hardware-info export.

## Control Flow
Entry loading treats invalid entries as empty, valid entries with any R/W/X bit or level 0 as leaves, and other valid entries as table pointers. Leaf installation writes ordinary PTEs or, for level-0 Svnapot 64 KiB mappings, repeats NAPOT entries across 16 base pages. Initialization selects top level from hardware VA width: 39, 48, or 57 bits.

## Dependencies
It depends on `defs_riscv.h`, generic page-table definitions, Linux bitfield/log2 helpers, and `linux/generic_pt/iommu.h`. The 64-bit instantiation uses 64-bit entries and exports iosatp/FSC mode information.

## Integration Points
`iommu_riscv64.c` instantiates this header with sign-extension, range flush, and Svnapot support. Generic map/unmap code calls the `pt_*` aliases provided by this file.

## Risks
The file has a FIXME asking whether RISC-V leaf writes need compare-exchange. Protection conversion rejects mappings with no read/write/execute permission. Svnapot behavior is valid only at level 0 and depends on runtime feature selection.

## Test/Build Signals
KUnit format configs cover Sv39, Sv48, Sv57, and Svnapot toggling. Hardware-info output should produce the expected PPN and iosatp mode for the selected top level.
