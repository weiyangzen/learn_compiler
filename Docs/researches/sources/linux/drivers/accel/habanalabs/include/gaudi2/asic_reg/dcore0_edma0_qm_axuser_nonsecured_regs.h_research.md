# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_edma0_qm_axuser_nonsecured_regs.h

## Purpose
This header maps the non-secured AXUSER programming bank for the `DCORE0_EDMA0_QM` queue manager.

## Important APIs/data structures
- HB AXUSER policy: `mmDCORE0_EDMA0_QM_AXUSER_NONSECURED_HB_ASID`, `...HB_MMU_BP`, `...HB_STRONG_ORDER`, `...HB_NO_SNOOP`, `...HB_WR_REDUCTION`, `...HB_RD_ATOMIC`, `...HB_QOS`, `...HB_EMEM_CPAGE`, `...HB_CORE`.
- Coordination and overrides: `...E2E_COORD`, `...HB_WR_OVRD_LO/HI`, `...HB_RD_OVRD_LO/HI`.
- LB policy: `...LB_COORD`, `...LB_LOCK`, `...LB_RSVD`, `...LB_OVRD`.
- Address span: `0x41CAB80` through `0x41CABCC`, 19 registers.

## Control flow
Software configures these registers to shape queue-manager-generated non-secure AXI transactions before work is pushed through EDMA0 QM paths.

## Dependencies
- No mask header in the subset, but the layout matches the AXUSER prototype used by other blocks.
- Closely coupled to `dcore0_edma0_qm_regs.h` and the queue manager’s command/data push paths.

## Integration points
- Non-secure queue-manager traffic setup.
- QoS, ASID, and coherency tuning for EDMA0 QM transactions.

## Risks
- Security domain is encoded in the bank name, so using this register set for secure traffic would be a serious integration error.
- Override registers can bypass safer default AXUSER composition.

## Test/build signals
- Build signal: macro-only.
- Runtime signal: bus traces or MMU telemetry should confirm expected non-secure transaction metadata.
