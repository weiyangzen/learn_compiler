# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_edma1_qm_axuser_nonsecured_regs.h

## Purpose
This header maps the non-secure AXUSER configuration bank for the `DCORE0_EDMA1_QM` queue manager.

## Important APIs/data structures
- HB policy registers: `mmDCORE0_EDMA1_QM_AXUSER_NONSECURED_HB_ASID` through `...HB_CORE`.
- Coordination and overrides: `...E2E_COORD`, `...HB_WR_OVRD_LO/HI`, `...HB_RD_OVRD_LO/HI`.
- LB policy registers: `...LB_COORD`, `...LB_LOCK`, `...LB_RSVD`, `...LB_OVRD`.
- Address span: `0x41DAB80` through `0x41DABCC`.

## Control flow
Driver code programs these offsets to define the AXI user metadata attached to EDMA1 QM non-secure traffic before queue activity begins.

## Dependencies
- Shares the AXUSER prototype shape seen in the EDMA0 QM and KDMA headers.
- Integrates with EDMA1 QM control code outside the listed subset.

## Integration points
- Non-secure EDMA1 queue-manager traffic setup.
- Debug of ASID, QoS, and ordering behavior for EDMA1-generated requests.

## Risks
- Wrong-bank programming is plausible because the register set is structurally identical to EDMA0.
- Security-domain mistakes are possible if secure and non-secure paths are not cleanly abstracted.

## Test/build signals
- Build signal: macro-only.
- Runtime signal: expected non-secure AXUSER tagging on EDMA1 queue-manager traffic.
