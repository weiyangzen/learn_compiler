# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/pmmu_hbw_stlb_masks.h

## Purpose
This header defines the bitfields for the Gaudi2 `PMMU_HBW_STLB` block, a high-bandwidth shared TLB/translation-cache unit. The macros describe how software configures translation lookup behavior, cache invalidation, hop-table interpretation, range invalidation, memory-cache behavior, interrupt masking, and ASID scrambling.

## Important APIs/data structures
- The exported API is the `PMMU_HBW_STLB_<REGISTER>_<FIELD>_{SHIFT,MASK}` macro family.
- Core translation-control fields include `ASID`, `HOP0_PA*`, `STLB_FEATURE_EN`, `STLB_AXI_CACHE`, and `HOP_CONFIGURATION`.
- Invalidation-related fields cover targeted cache invalidation, invalidate-all flow, page-size selection, consumer/hit counters, and range-based invalidation boundaries.
- Memory-cache control fields expose invalidation status, base address programming, cache-hop enables, prefetch enables, bypass, release-after-invalidate, L0 cache settings, and read `ARPROT`.
- Threshold and interrupt fields include per-hop set thresholds and `MULTI_HIT_INTERRUPT_MASK`.
- ASID scrambling fields include enable control plus a sequence of polynomial-matrix entries, indicating programmable ASID remapping/scrambling logic.

## Control flow
- The file itself is a table of fields, but it strongly implies a driver control sequence.
- Software would first program address-space context and hop configuration, then enable lookup/caching features in `STLB_FEATURE_EN`.
- Invalidation flows are clearly staged: choose invalidate mode or range, set base/range parameters, trigger invalidation, then poll status/hit/consumer counters.
- Memory-cache tuning is a separate control path: configure cache bases and cache-hop policies, then optionally invalidate and monitor `MEM_CACHE_INV_STATUS`.
- ASID scrambling is a late-stage policy layer: load the polynomial matrix and then enable scrambling when the desired mapping is complete.

## Dependencies
- The masks depend directly on `pmmu_hbw_stlb_regs.h` for the corresponding register addresses.
- Higher-level MMU code is required to know when to invalidate, which ASID to use, what the hop layout means, and how page sizes are encoded.
- The file also relies on the surrounding PMMU architecture for meaning; the macros alone do not describe translation algorithms, only field placements.

## Integration points
- This header integrates with PMMU/TLB management code for Gaudi2 high-bandwidth memory access.
- It is a key dependency for TLB invalidation logic, especially ASID-scoped or address-range-scoped flushing.
- The AXI cache/protection and memory-cache settings connect the translation block to fabric policy and backend memory behavior.
- The ASID scrambler fields suggest integration with isolation or anti-aliasing policy across contexts using the same translation hardware.

## Risks
- Translation hardware configuration is stateful; using the wrong field sequence can leave stale translations active.
- Range invalidation and invalidate-all flows are easy places for fence or polling bugs because status is separated from trigger registers.
- The polynomial-matrix scrambler settings are particularly error-prone: they are dense, repetitive, and hardware-specific.
- Some fields are wide counters or address fragments while others are single-bit enables; accidental whole-word writes without masking would be dangerous.
- Multi-page-size, bypass, and caching flags affect both correctness and performance, so small programming mistakes can have outsized effects.

## Test/build signals
- The file has strong structural consistency: almost every register field has a matching `SHIFT` and `MASK`.
- It is purely declarative and guarded, so compile-time risk is low.
- Runtime validation would require MMU-focused tests: translation lookup success, invalidate-all behavior, ASID-specific flushes, range invalidation, cache idle/done polling, and multi-hit interrupt handling.
- The auto-generated banner is a maintenance signal that the authoritative source is likely a hardware register database rather than hand-maintained code.
