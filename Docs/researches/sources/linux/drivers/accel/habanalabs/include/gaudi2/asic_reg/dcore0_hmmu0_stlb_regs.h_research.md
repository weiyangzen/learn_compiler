# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_hmmu0_stlb_regs.h

## Purpose
This header maps the `DCORE0_HMMU0_STLB` register bank, the shared-TLB/cache maintenance and ASID-scrambler surface for HMMU0.

## Important APIs/data structures
- State and invalidation: `mmDCORE0_HMMU0_STLB_BUSY`, `ASID`, `CACHE_INV`, `INV_ALL_*`, `INV_PS`, `INV_CONSUMER_INDEX`, `INV_HIT_COUNT`, `INV_SET`.
- Feature/cache configuration: `STLB_FEATURE_EN`, `STLB_AXI_CACHE`, `HOP_CONFIGURATION`, `LINK_LIST_LOOKUP_MASK_*`, `SRAM_INIT`, `MEM_CACHE_*`, `SET_THRESHOLD_HOP*`, `MEM_L0_CACHE_CFG`, `MEM_READ_ARPROT`.
- Interrupt and range invalidation: `MULTI_HIT_INTERRUPT_CLR`, `MULTI_HIT_INTERRUPT_MASK`, `RANGE_CACHE_INVALIDATION`, `RANGE_INV_START_*`, `RANGE_INV_END_*`.
- ASID scrambler: `ASID_SCRAMBLER_CTRL`, `ASID_SCR_POLY_MATRIX_H3_0..9`, `ASID_SCR_POLY_MAT_H3_10..18`.
- Address span: `0x4081000` through `0x408114C`, 59 registers.

## Control flow
The bank is intended for MMU maintenance code:
1. Configure STLB/cache features and optional ASID scrambling.
2. Issue invalidate commands over full, set-based, or address-range scopes.
3. Poll busy/status registers and handle multi-hit interrupts when necessary.

## Dependencies
- Field definitions are in `dcore0_hmmu0_stlb_masks.h`.
- Higher-level MMU policy lives in `dcore0_hmmu0_mmu_regs.h`.
- Consumed by address-space management and fault-recovery code.

## Integration points
- IOMMU/HMMU invalidation helpers.
- Debug of stale translations or set-threshold tuning.

## Risks
- Busy/invalidation sequencing must be respected by callers; this header alone does not encode those rules.
- The ASID scrambler register sequence is long and stateful enough to deserve helper functions.

## Test/build signals
- Build signal: macro-only.
- Runtime signal: invalidation correctness, range invalidation precision, and stable ASID scrambling behavior.
