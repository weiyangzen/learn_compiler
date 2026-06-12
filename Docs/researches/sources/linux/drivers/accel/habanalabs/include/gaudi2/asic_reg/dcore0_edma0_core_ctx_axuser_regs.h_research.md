# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_edma0_core_ctx_axuser_regs.h

## Purpose
This header maps the `DCORE0_EDMA0_CORE_CTX_AXUSER` register bank, the per-context AXUSER programming surface for EDMA0 core transactions in DCORE0.

## Important APIs/data structures
- HB AXUSER registers: `mmDCORE0_EDMA0_CORE_CTX_AXUSER_HB_ASID`, `...HB_MMU_BP`, `...HB_STRONG_ORDER`, `...HB_NO_SNOOP`, `...HB_WR_REDUCTION`, `...HB_RD_ATOMIC`, `...HB_QOS`, `...HB_EMEM_CPAGE`, `...HB_CORE`.
- Coordination/override: `...E2E_COORD`, `...HB_WR_OVRD_LO/HI`, `...HB_RD_OVRD_LO/HI`.
- LB AXUSER controls: `...LB_COORD`, `...LB_LOCK`, `...LB_RSVD`, `...LB_OVRD`.
- Address span: `0x41CB800` through `0x41CB84C`, 19 registers.

## Control flow
Driver code is expected to program these AXUSER registers before or alongside the corresponding EDMA0 context descriptor and then commit the context through the core context bank.

## Dependencies
- There is no matching mask file in the listed subset, so callers likely reuse shared AXUSER field conventions or another generated header outside this work item.
- Closely coupled to `dcore0_edma0_core_ctx_regs.h`.

## Integration points
- EDMA0 context creation with MMU-aware ASID and ordering policy.
- Debug paths inspecting read/write metadata on failed DMA transactions.

## Risks
- Identical naming pattern to other AXUSER banks encourages wrong-header reuse across engines.
- HB and LB overrides can diverge, so partial programming may yield non-obvious bus behavior.

## Test/build signals
- Build signal: compile-time macro resolution.
- Runtime signal: correct EDMA0 MMU attribution, snoop/ordering behavior, and override visibility in register dumps.
