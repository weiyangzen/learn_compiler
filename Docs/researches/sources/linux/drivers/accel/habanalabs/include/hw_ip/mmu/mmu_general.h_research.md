# Research: sources/linux/drivers/accel/habanalabs/include/hw_ip/mmu/mmu_general.h

## Purpose
Provides architecture-neutral MMU constants shared across HabanaLabs MMU implementations: page sizes, PTE flag masks, hop-table sizing, hop numbering, and configuration timeouts.

## Important APIs/Data Structures
- Page geometry constants: `PAGE_SHIFT_*` and `PAGE_SIZE_*` for 4K through 1G mappings.
- PTE flag masks: `PAGE_PRESENT_MASK`, `SWAP_OUT_MASK`, `LAST_MASK`, `FLAGS_MASK`, `HOP_PHYS_ADDR_MASK`.
- Table sizing constants: `HL_PTE_SIZE`, `HOP_PTE_ENTRIES_512`, `HOP_TABLE_SIZE_512_PTE`, `HOP0_512_PTE_TABLES_TOTAL_SIZE`.
- Register programming shifts: `MMU_HOP0_PA43_12_SHIFT`, `MMU_HOP0_PA49_44_SHIFT`, `MMU_HOP0_PA63_44_SHIFT`.
- `enum mmu_hop_num` standardizes hop numbering from `MMU_HOP0` to `MMU_HOP5`.

## Control Flow
The file itself is declarative. MMU map/unmap code uses these constants to decide page-table depth, encode PTE flags, size allocations, and poll for MMU configuration completion.

## Dependencies
- Assumes types like `u64` and macros such as `_BITUL` and `MAX_ASID` are available from broader driver headers.
- Version-specific MMU headers build on these generic definitions.

## Integration Points
- Common MMU code can use `enum mmu_hop_num` and the page constants without caring about a specific IP revision.
- Versioned files such as `mmu_v1_0.h`, `mmu_v1_1.h`, and `mmu_v2_0.h` refine address-bit slicing on top of this base.

## Risks
- `MAX_ASID` is external; if it drifts from hardware reality, `HOP0_512_PTE_TABLES_TOTAL_SIZE` becomes misleading.
- Generic constants can be misapplied to hardware revisions with different supported page sizes or table depth.

## Test/Build Signals
- Build signal is successful compilation of MMU code using these constants.
- Runtime signals are correct address translation, stable MMU table sizing, and no timeout during configuration polling.
