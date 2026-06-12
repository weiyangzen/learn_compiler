# Research: sources/linux/drivers/accel/habanalabs/include/hw_ip/mmu/mmu_v1_0.h

## Purpose
Defines version 1.0 MMU virtual-address slicing and register offsets for programming the hop0 physical address and observing ASID busy state.

## Important APIs/Data Structures
- Address masks: `MMU_V1_0_HOP0_MASK` through `MMU_V1_0_HOP4_MASK`.
- Bit shifts: `MMU_V1_0_HOP0_SHIFT` through `MMU_V1_0_HOP4_SHIFT`.
- MMIO register offsets: `MMU_HOP0_PA43_12`, `MMU_HOP0_PA49_44`, and `MMU_ASID_BUSY`.

## Control Flow
No direct control flow exists. MMU programming code uses these masks and shifts to:
1. Decompose a virtual address into hop indexes.
2. Program hop0 base address registers.
3. Poll `MMU_ASID_BUSY` around ASID configuration updates.

## Dependencies
- Intended to be used together with `mmu_general.h`.
- Depends on external MMU driver code to sequence register writes and table walks.

## Integration Points
- Address-translation helpers can specialize their hop extraction for MMU v1.0.
- Register-access code can use the provided offsets when installing page-table roots per ASID.

## Risks
- Bit-slicing definitions are revision-specific; using them on later MMU generations would corrupt translation state.
- The file covers only five hops, so consumers must match it to a compatible page-table topology.

## Test/Build Signals
- Build signal is straightforward inclusion by v1.0 MMU support code.
- Runtime signals are successful mappings, correct ASID programming, and absence of translation faults caused by wrong hop extraction.
