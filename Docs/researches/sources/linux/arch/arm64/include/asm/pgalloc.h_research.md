# Research: sources/linux/arch/arm64/include/asm/pgalloc.h

## Purpose
Defines the arm64 page-table allocation/population helpers that connect generic pgalloc code to the architecture’s multi-level descriptor formats and execution-permission rules.

## Important APIs/Data Structures
Important interfaces are `__pud_populate()`, `pud_populate()`, `__p4d_populate()`, `p4d_populate()`, `pud_free()`, `__pgd_populate()`, `pgd_populate()`, `pgd_alloc()`, `pgd_free()`, `__pmd_populate()`, `pmd_populate_kernel()`, and `pmd_populate()`.

## Control Flow
At each configured page-table level, the helpers build table descriptors with `TABLE_AF` plus PXN/UXN bits chosen based on whether the mapping belongs to `init_mm` or a user mm. The presence of 4th or 5th levels is gated both by build-time `CONFIG_PGTABLE_LEVELS` and runtime `pgtable_l4_enabled()` or `pgtable_l5_enabled()`, so the helpers can be compiled into kernels that support multiple VA-size modes.

## Dependencies
Depends on `pgtable-hwdef.h`, processor/cache/TLB helpers, generic pgalloc support, and runtime page-table-level predicates.

## Integration Points
Used by core arm64 page-table construction code in memory management, early boot mappings, and user address-space setup.

## Risks
Wrong table descriptor attributes can make page-table pages executable or inaccessible in the wrong context. The runtime-gated level helpers are also easy to get wrong in mixed 48/52-bit VA support configurations.

## Test/Build Signals
Signals are successful page-table allocation across supported VA/page-table-level modes and absence of MMU faults caused by malformed table descriptors.
