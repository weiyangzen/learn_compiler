# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/arc_farm_kdma_masks.h

## Purpose
This header defines the bitfield schema for the top-level `ARC_FARM_KDMA` DMA-core register bank. It covers enable/halt/flush control, AXI read/write limits and cache attributes, error reporting, status capture, debug counters, low-power state, local-to-host compare/mask registers, idle indication, and APB access control.

## Important APIs/data structures
- Core control: `ARC_FARM_KDMA_CFG_0_*`, `CFG_1_*`, `PROT_*`, `CKG_*`.
- Read-path tuning: `RD_GLBL_*`, `RD_HBW_MAX_OUTSTAND_*`, `RD_HBW_MAX_SIZE_*`, `RD_HBW_ARCACHE_*`, `RD_HBW_INFLIGHTS_*`, `RD_*_RATE_LIM_CFG_*`, plus LBW variants.
- Write-path tuning: `WR_HBW_MAX_OUTSTAND_*`, `WR_HBW_MAX_AWID_*`, `WR_HBW_AWCACHE_*`, `WR_HBW_INFLIGHTS_*`, LBW variants, and `WR_COMP_AWUSER_*`.
- Fault handling: `ERR_CFG_*`, `ERR_CAUSE_*`, `ERRMSG_ADDR_*`, `ERRMSG_WDATA_*`.
- Status capture: `STS0_*`, `STS1_*`, `STS_RD_*`, `STS_WR_*`.
- Debug/power: `PWRLP_CFG_*`, `PWRLP_STS_*`, `DBG_DESC_CNT_*`, `DBG_STS_*`, `DBG_BUF_STS_*`, `DBG_RD_DESC_ID_*`, `DBG_WR_DESC_ID_*`.
- Fabric-facing controls: `E2E_CRED_ASYNC_CFG_*`, `L2H_CMPR_*`, `L2H_MASK_*`, `IDLE_IND_MASK_*`, `APB_ENABLER_*`.

## Control flow
Expected software sequence:
1. Enable or halt the engine via `CFG_0`/`CFG_1`.
2. Tune HBW/LBW read and write channel limits and cache behavior.
3. Program error-message destinations if the block reports through memory.
4. Observe status/debug registers and idle indication during execution.

## Dependencies
- Register offsets are in `arc_farm_kdma_regs.h`.
- Per-transfer state is split into `arc_farm_kdma_ctx_*`.
- Clock management is split into `arc_farm_kdma_kdma_cgm_regs.h`.

## Integration points
- DMA-engine bring-up and steady-state configuration.
- Performance tuning for bandwidth, outstanding transaction depth, and AXI cache policy.
- Error handling paths that decode `ERR_CAUSE` and inspect captured context/address information.

## Risks
- The read and write path fields are symmetrical enough to invite copy/paste mistakes.
- Status registers capture context and address state; misreading them can misattribute the failing transaction.
- Idle-indication fields combine counters and booleans in one register, which is easy to decode incorrectly.

## Test/build signals
- Build signal: macro-only header.
- Runtime signal: throughput tuning, halt/flush handling, and error injection are the meaningful validation paths.
- Debug signal: `DBG_*`, `STS_*`, and `IDLE_IND_MASK` should be exercised in failure-triage tooling.
