# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/pmmu_hbw_stlb_regs.h

## Purpose
This header supplies the MMIO register addresses for the Gaudi2 `PMMU_HBW_STLB` shared-TLB block. It maps the control/status surface for translation lookup state, invalidate operations, memory-cache behavior, interrupt control, range invalidation, and ASID scrambling coefficients.

## Important APIs/data structures
- The address API is the `mmPMMU_HBW_STLB_*` macro family.
- Translation state is represented by registers such as `BUSY`, `ASID`, `HOP0_PA43_12`, `HOP0_PA63_44`, `STLB_FEATURE_EN`, `STLB_AXI_CACHE`, and `HOP_CONFIGURATION`.
- Flush/invalidation state is represented by `CACHE_INV*`, `INV_ALL_*`, `INV_PS`, `INV_CONSUMER_INDEX`, `INV_HIT_COUNT`, `INV_SET`, and the range-invalidation register group.
- Memory-cache sub-block registers include `MEM_CACHE_INVALIDATION`, `MEM_CACHE_INV_STATUS`, `MEM_CACHE_BASE_*`, `MEM_CACHE_CONFIG`, `MEM_L0_CACHE_CFG`, and `MEM_READ_ARPROT`.
- Additional tuning/observability registers include hop thresholds, multi-hit interrupt control, and an ASID scrambler coefficient bank running from `ASID_SCR_POLY_MATRIX_H3_0` through `ASID_SCR_POLY_MAT_H3_18`.

## Control flow
- The register layout suggests a classic MMU-control flow: configure lookup context and hop topology, enable desired features, issue invalidations as mappings change, then observe busy/status counters.
- Invalidation operations appear to be parameterized first and triggered second, with result/status counters available in adjacent registers.
- Range invalidation is a more specific path that requires start/end programming before execution.
- The ASID scrambler block is configured as a table: software populates many coefficient registers, then controls the feature through `ASID_SCRAMBLER_CTRL`.
- Memory-cache configuration is separate from translation lookup enablement, implying an additional performance/policy pass during initialization.

## Dependencies
- This file depends on `pmmu_hbw_stlb_masks.h` for field-level semantics.
- It requires external MMIO helpers and PMMU management code elsewhere in the driver stack.
- Correct integration also depends on the rest of the address-translation pipeline, since this block likely participates in a multi-hop page-table walk design.

## Integration points
- The file is central to Gaudi2 MMU invalidation and translation-cache management for high-bandwidth paths.
- It likely integrates with context-switch code through `ASID` and the scrambler controls.
- Hop configuration and memory-cache tuning connect this block to page-table layout policy and memory-system performance tuning.
- The multi-hit interrupt register suggests fault/diagnostic integration as well as steady-state translation service.

## Risks
- Address families are close together and semantically related, so confusing a trigger register with a status register would be easy.
- The wide series of ASID polynomial registers is an obvious indexing risk.
- Mixing lookup enable/bypass/caching settings incorrectly could yield either invalid translations or hard-to-debug performance regressions.
- Because this is only an address map, incorrect field composition from external code will compile without warning.

## Test/build signals
- The header is cleanly auto-generated and syntactically trivial to include.
- The contiguous register ranges and grouped families are a strong structural signal that the map is internally coherent.
- No tests live here; confidence must come from PMMU initialization tests, ASID switch tests, invalidate latency/status checks, and translation fault-path coverage.
- Successful pairing with the corresponding masks file is the main static validation signal available from these sources alone.
