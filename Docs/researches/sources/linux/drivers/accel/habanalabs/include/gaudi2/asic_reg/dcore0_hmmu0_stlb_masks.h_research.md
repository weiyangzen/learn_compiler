# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_hmmu0_stlb_masks.h

## Purpose
This header defines bitfields for `DCORE0_HMMU0_STLB`, the shared TLB/cache side of HMMU0. It covers invalidation sequencing, hop/base address configuration, feature flags, memory-cache control, multi-hit interrupt handling, range invalidation, and ASID scrambler polynomial programming.

## Important APIs/data structures
- Base state: `BUSY_*`, `ASID_*`, `HOP0_PA*_*`.
- Invalidation engine: `CACHE_INV_*`, `INV_ALL_*`, `INV_PS_*`, `INV_CONSUMER_INDEX_*`, `INV_HIT_COUNT_*`, `INV_SET_*`, `RANGE_CACHE_INVALIDATION_*`, `RANGE_INV_START_*`, `RANGE_INV_END_*`.
- Feature/config: `STLB_FEATURE_EN_*`, `STLB_AXI_CACHE_*`, `HOP_CONFIGURATION_*`, `LINK_LIST_LOOKUP_MASK_*`, `SRAM_INIT_*`, `MEM_CACHE_*`, `SET_THRESHOLD_HOP*_*`, `MEM_L0_CACHE_CFG_*`, `MEM_READ_ARPROT_*`.
- Interrupting: `MULTI_HIT_INTERRUPT_CLR_*`, `MULTI_HIT_INTERRUPT_MASK_*`.
- ASID scrambling: `ASID_SCRAMBLER_CTRL_*` and polynomial matrix registers `ASID_SCR_POLY_MATRIX_H3_*` / `ASID_SCR_POLY_MAT_H3_*`.

## Control flow
Typical runtime flow:
1. Configure STLB feature bits, cache behavior, and hop thresholds.
2. Trigger global, set-based, or range invalidations and monitor busy/consumer progress.
3. Manage multi-hit interrupt state.
4. Optionally program the ASID scrambler matrix during secure/virtualization setup.

## Dependencies
- Register offsets come from `dcore0_hmmu0_stlb_regs.h`.
- Works in concert with `dcore0_hmmu0_mmu_*`.
- Consumed by TLB invalidation helpers and MMU maintenance code.

## Integration points
- MMU shootdown or address-space teardown paths.
- Bring-up for STLB cache features and ASID scrambling.
- Debug of stale translations or multi-hit anomalies.

## Risks
- Invalidation sequencing is usually timing-sensitive; misuse of producer/consumer indices can leave stale entries resident.
- The long polynomial matrix tail is easy to partially program or misindex.
- Multi-hit interrupts and invalidation state can race if clear/mask ordering is wrong.

## Test/build signals
- Build signal: macro-only.
- Runtime signal: reliable TLB invalidation, stable cache-init behavior, and correct multi-hit interrupt handling.
- Address-space stress tests are especially relevant for this header.
