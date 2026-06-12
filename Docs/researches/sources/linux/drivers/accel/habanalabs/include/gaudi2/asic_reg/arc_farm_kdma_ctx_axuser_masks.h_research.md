# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/arc_farm_kdma_ctx_axuser_masks.h

## Purpose
This header defines the bitfield layout for the `ARC_FARM_KDMA_CTX_AXUSER` register bank. It describes how software packs AXI user attributes for a KDMA context, especially ASID, MMU bypass, ordering, snoop, QoS, override, and low-bandwidth coordination fields.

## Important APIs/data structures
- `ARC_FARM_KDMA_CTX_AXUSER_HB_ASID_*`: read/write ASID packing.
- `...HB_MMU_BP_*`: high-bandwidth MMU-bypass bits for reads and writes.
- `...HB_STRONG_ORDER_*`, `...HB_NO_SNOOP_*`, `...HB_WR_REDUCTION_*`, `...HB_RD_ATOMIC_*`: bus attribute control fields.
- `...HB_QOS_*`, `...HB_EMEM_CPAGE_*`, `...HB_CORE_*`: QoS and endpoint tagging.
- `...E2E_COORD_*`: end-to-end coordination field layout.
- `...HB_WR_OVRD_*`, `...HB_RD_OVRD_*`, `...LB_OVRD_*`: explicit AXUSER override payloads.
- `...LB_COORD_*`, `...LB_LOCK_*`, `...LB_RSVD_*`: low-bandwidth path coordination and lock bits.

## Control flow
The header itself has no control flow. Consuming code should:
1. Select the relevant AXUSER register from `arc_farm_kdma_ctx_axuser_regs.h`.
2. Pack field values with the `SHIFT`/`MASK` macros.
3. Write coherent read/write AXUSER state before committing a KDMA context.

## Dependencies
- Designed to be used alongside `arc_farm_kdma_ctx_axuser_regs.h`.
- Relies on common Linux bitfield composition patterns in surrounding driver code.
- Indirectly depends on KDMA context programming flow from `arc_farm_kdma_ctx_regs.h`.

## Integration points
- KDMA context setup paths that need per-context ASID tagging and memory-ordering policy.
- MMU integration code controlling bypass and page-coloring attributes.
- Security-sensitive code that differentiates HB and LB transaction metadata.

## Risks
- Independent read/write fields in a single register increase the chance of half-updated state if callers do not mask carefully.
- AXUSER bugs are subtle: wrong ASID or ordering bits can surface as translation failures or coherency problems far from the call site.
- Reserved fields exist and should be preserved or written conservatively.

## Test/build signals
- Build signal: macros are compile-time only and need no generated code.
- Runtime signal: KDMA transfers should show expected ASID/ordering behavior under IOMMU or MMU tracing.
- Regression signal: failures often appear as address-translation faults, stale reads, or inconsistent QoS behavior rather than direct compile errors.
