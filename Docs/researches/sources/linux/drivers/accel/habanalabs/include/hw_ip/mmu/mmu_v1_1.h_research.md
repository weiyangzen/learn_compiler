# Research: sources/linux/drivers/accel/habanalabs/include/hw_ip/mmu/mmu_v1_1.h

## Purpose
Defines MMU v1.1 address slicing and MMIO offsets. It is structurally close to v1.0 but uses a different register layout for ASID and hop0 programming.

## Important APIs/Data Structures
- Address masks: `MMU_V1_1_HOP0_MASK` through `MMU_V1_1_HOP4_MASK`.
- Bit shifts: `MMU_V1_1_HOP0_SHIFT` through `MMU_V1_1_HOP4_SHIFT`.
- Register offsets: `MMU_ASID`, `MMU_HOP0_PA43_12`, `MMU_HOP0_PA49_44`, and `MMU_BUSY`.

## Control Flow
The header is declarative. MMU control paths consume it to split virtual addresses into hop indexes, write the root page-table address, select the active ASID, and poll the busy bit until programming completes.

## Dependencies
- Meant to layer on top of generic MMU definitions from `mmu_general.h`.
- Requires external MMIO accessors and MMU-management logic.

## Integration Points
- Version selection logic in a shared MMU driver can swap v1.0 and v1.1 register layouts without changing higher-level map/unmap semantics.
- Address-walk helpers can reuse the same five-hop model while changing only register offsets.

## Risks
- Superficial similarity to v1.0 makes accidental cross-use plausible.
- Busy polling now targets `MMU_BUSY` rather than `MMU_ASID_BUSY`, so wrong version selection would hang or report false readiness.

## Test/Build Signals
- Build signal is compatibility with code compiled for the v1.1 register set.
- Runtime signals are correct ASID selection and stable mappings on hardware using the v1.1 block.
