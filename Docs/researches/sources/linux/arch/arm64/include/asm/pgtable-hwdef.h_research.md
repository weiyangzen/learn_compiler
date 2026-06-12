# Research: sources/linux/arch/arm64/include/asm/pgtable-hwdef.h

## Purpose
Defines the raw arm64 hardware page-table geometry and descriptor bit encodings used by the rest of the architecture MM code: level shifts, entry counts, contiguous mapping sizes, PTE/PMD/PUD/P4D/PGD bit fields, TCR fields, and TTBR layout helpers.

## Important APIs/Data Structures
Important items include `PTDESC_ORDER`, `PTDESC_TABLE_SHIFT`, `ARM64_HW_PGTABLE_LEVELS()`, `ARM64_HW_PGTABLE_LEVEL_SHIFT()`, `PTRS_PER_*`, `PMD_SHIFT/SIZE`, `PUD_SHIFT/SIZE`, `PGDIR_SHIFT/SIZE`, `CONT_PTE_*`, `CONT_PMD_*`, descriptor bits like `PTE_VALID`, `PTE_PXN`, `PTE_UXN`, `PTE_DBM`, section/table attributes at each level, `PTE_ATTRINDX()`, `PTE_S2_MEMATTR()`, `TCR_*` aliases, and TTBR 52-bit/52-VA helpers.

## Control Flow
This file is entirely compile-time geometry. It derives how many address bits each translation level resolves from page size and descriptor size, then builds all higher-level shifts, sizes, and masks from that base. After that it enumerates the exact hardware bit encodings for block, page, table, memory-attribute, permission, contiguous, BTI, pkey overlay, and translation-control fields used across the architecture.

## Dependencies
Depends on `memory.h` for VA bits and page-size context, and on generic types/macros for bit manipulation.

## Integration Points
This is the low-level source of truth for arm64 MMU descriptor encoding. Core MM, KVM stage-2 code, boot page-table setup, pgalloc helpers, and memory-layout calculations all consume it.

## Risks
Any error here propagates everywhere. Descriptor-bit mistakes can invalidate the entire page-table implementation, while shift/size mistakes can produce overlapping mappings or invalid table walks. It is one of the highest-blast-radius headers in the architecture.

## Test/Build Signals
Signals are clean builds across page-size and VA-bit configs, successful MMU bring-up, correct contiguous-mapping behavior, and stable stage-1/stage-2 translation across supported hardware modes.
