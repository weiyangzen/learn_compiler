# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_edma1_core_ctx_axuser_regs.h

## Purpose
This header maps the per-context AXUSER bank for `DCORE0_EDMA1_CORE`, providing the same AXUSER programming surface as EDMA0 but at the EDMA1 address base.

## Important APIs/data structures
- HB transaction metadata registers: `mmDCORE0_EDMA1_CORE_CTX_AXUSER_HB_ASID` through `...HB_CORE`.
- Coordination and explicit override registers: `...E2E_COORD`, `...HB_WR_OVRD_LO/HI`, `...HB_RD_OVRD_LO/HI`.
- LB metadata registers: `...LB_COORD`, `...LB_LOCK`, `...LB_RSVD`, `...LB_OVRD`.
- Address span: `0x41DB800` through `0x41DB84C`.

## Control flow
This bank is programmed as part of EDMA1 context setup before the associated descriptor is committed to the engine.

## Dependencies
- No mask header is in the subset, but semantics match the common AXUSER prototype.
- Consumed alongside the EDMA1 core context bank, which is outside this work item.

## Integration points
- EDMA1 transaction attribute setup for ASID, QoS, ordering, and overrides.
- Debug of EDMA1-specific MMU or coherency issues.

## Risks
- Easy to confuse with EDMA0 because only the engine number and base address differ.
- Lack of in-scope field masks makes semantic misuse more likely if code is not centralized.

## Test/build signals
- Build signal: compile-time macro resolution.
- Runtime signal: expected EDMA1 bus metadata in traces or fault-dump correlation.
