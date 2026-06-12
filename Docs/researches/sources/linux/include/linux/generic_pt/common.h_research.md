# Research: sources/linux/include/linux/generic_pt/common.h

## Purpose
This header defines common state and feature flags for the generic radix page-table framework. The framework targets hardware-style radix tables and lets format-specific code share algorithms while preserving fully inlined format operations.

## Important APIs/Data Structures
`struct pt_common` stores an encoded top-of-table pointer/level, maximum output-address and virtual-address widths, and a feature bitmap. `PT_TOP_LEVEL_BITS` and `PT_TOP_LEVEL_MASK` define pointer-level packing. `enum pt_features` includes DMA incoherence, full VA, dynamic top, sign extension, and range-flush policies. Format marker structs include `pt_amdv1`, `pt_vtdss`, `pt_riscv_32`, `pt_riscv_64`, and `pt_x86_64`, with format-specific feature bits for encrypted tables, forced coherence, writeability quirks, and RISC-V Svnapot.

## Control Flow
Format-specific page-table implementations embed `struct pt_common`, set capability limits and feature bits at init, and generic algorithms interpret those flags to validate addresses, manage dynamic top levels, and choose flush behavior.

## Dependencies
The header depends on generic types, build assertions, and bit helpers.

## Integration Points
It is consumed by `generic_pt/iommu.h` and format-specific implementations for AMD, Intel VT-d scalable mode, RISC-V, and x86-64 page-table styles.

## Risks
`top_of_table` must be accessed with `READ_ONCE`/`WRITE_ONCE` and relies on pointer alignment for level packing. Feature bits alter address validation and hardware synchronization semantics; wrong settings can expose invalid translations.

## Test/Build Signals
Build all generic page-table formats. Runtime signals include address-width validation, dynamic-top expansion, sign-extended VA handling, DMA-incoherent table updates, and format-specific feature toggles.
