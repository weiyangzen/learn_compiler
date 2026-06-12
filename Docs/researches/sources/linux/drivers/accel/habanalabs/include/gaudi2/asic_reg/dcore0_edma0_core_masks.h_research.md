# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_edma0_core_masks.h

## Purpose
This header defines bitfields for the `DCORE0_EDMA0_CORE` DMA-core register bank. Its content closely matches the generic DMA-core layout: enable/halt/flush, protocol mode, read/write bandwidth tuning, error reporting, status capture, low-power state, debug counters, L2H compare/mask, idle indication, and APB gating.

## Important APIs/data structures
- Core control fields: `DCORE0_EDMA0_CORE_CFG_0_*`, `CFG_1_*`, `PROT_*`, `CKG_*`.
- Read-path tuning for HBW and LBW channels: `RD_*`.
- Write-path tuning for HBW/LBW and completion writes: `WR_*`, `WR_COMP_*`.
- Error and error-message fields: `ERR_CFG_*`, `ERR_CAUSE_*`, `ERRMSG_*`.
- Read/write context status capture: `STS_RD_*`, `STS_WR_*`, `STS0_*`, `STS1_*`.
- Power/debug fields: `PWRLP_*`, `DBG_*`.
- Fabric-facing and observability fields: `E2E_CRED_ASYNC_CFG_*`, `L2H_*`, `IDLE_IND_MASK_*`, `APB_ENABLER_*`.

## Control flow
Expected runtime use:
1. Configure the EDMA0 core and its HBW/LBW read/write limits.
2. Submit work through the separate context bank.
3. Inspect status/error/debug fields to track live or failing transactions.
4. Use idle and APB enable bits when quiescing or probing the block.

## Dependencies
- Register addresses live in `dcore0_edma0_core_regs.h`.
- Context state uses `dcore0_edma0_core_ctx_regs.h` and `...ctx_axuser_regs.h`.
- Structural semantics mirror other generated DMA-core headers in this subset.

## Integration points
- EDMA0 core bring-up and performance tuning.
- Fault analysis for read/write address and context selection failures.

## Risks
- Similarity to KDMA masks means subtle wrong-header inclusion can compile yet configure the wrong block.
- Context-status fields need correct interpretation to avoid blaming the wrong descriptor on failure.

## Test/build signals
- Build signal: macro-only.
- Runtime signal: rate-limit tuning, flush/halt handling, and status/error reporting behavior under transfer load.
