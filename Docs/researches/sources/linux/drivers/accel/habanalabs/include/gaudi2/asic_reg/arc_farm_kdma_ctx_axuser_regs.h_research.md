# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/arc_farm_kdma_ctx_axuser_regs.h

## Purpose
This header provides the MMIO offsets for the `ARC_FARM_KDMA_CTX_AXUSER` block, the per-context AXUSER programming surface for the ARC farm KDMA engine.

## Important APIs/data structures
- High-bandwidth transaction attribute registers: `mmARC_FARM_KDMA_CTX_AXUSER_HB_ASID`, `...HB_MMU_BP`, `...HB_STRONG_ORDER`, `...HB_NO_SNOOP`, `...HB_WR_REDUCTION`, `...HB_RD_ATOMIC`, `...HB_QOS`, `...HB_EMEM_CPAGE`, `...HB_CORE`.
- Coordination and override registers: `...E2E_COORD`, `...HB_WR_OVRD_LO/HI`, `...HB_RD_OVRD_LO/HI`.
- Low-bandwidth attribute registers: `...LB_COORD`, `...LB_LOCK`, `...LB_RSVD`, `...LB_OVRD`.
- Address span: `0x4E8B800` through `0x4E8B84C`, 19 registers total.

## Control flow
Typical use is:
1. Program HB and LB AXUSER attributes for the current KDMA context.
2. Apply override values when default protocol-derived metadata is insufficient.
3. Hand control back to the broader KDMA context commit path.

## Dependencies
- Companion field definitions live in `arc_farm_kdma_ctx_axuser_masks.h`.
- Consumed by code that already knows the KDMA base mapping and current context selection.
- Related to `arc_farm_kdma_ctx_regs.h`, where the actual transfer geometry and commit register live.

## Integration points
- KDMA context initialization and teardown.
- MMU/IOMMU-aware transfer configuration.
- Debug paths that dump per-context AXUSER state when DMA transactions misbehave.

## Risks
- Because the registers are adjacent and similarly named, copy/paste errors between HB and LB programming are likely.
- Writing override registers without matching mask definitions can silently encode wrong protocol metadata.
- This file alone does not express sequencing; callers must know when AXUSER state becomes live.

## Test/build signals
- Build signal: code including the header should compile without any runtime scaffolding.
- Runtime signal: successful context execution with expected ASID/QoS/ordering properties is the real validation.
- Debug signal: register dump parity with the mask header is useful when inspecting bad DMA transactions.
