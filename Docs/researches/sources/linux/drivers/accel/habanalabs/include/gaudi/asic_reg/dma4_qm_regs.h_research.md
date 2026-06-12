# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/dma4_qm_regs.h

## Purpose
This file provides the queue-manager register definitions for the `DMA4_QM` block. Software uses these constants to manage DMA4 producer/completion queues, command-processor state, arbitration policy, and diagnostic access.

## Important APIs/data structures
The main register families are:

- Global configuration and fault capture: `mmDMA4_QM_GLBL_CFG*`, `GLBL_PROT`, `GLBL_ERR_CFG`, `GLBL_SECURE_PROPS_*`, `GLBL_NON_SECURE_PROPS_*`, `GLBL_STS*`, `GLBL_MSG_EN_*`, `GLBL_AXCACHE`, `GLBL_ERR_ADDR_*`, `GLBL_ERR_WDATA`, `GLBL_MEM_INIT_BUSY`.
- Producer queues: `PQ_BASE_{LO,HI}_*`, `PQ_SIZE_*`, `PQ_PI_*`, `PQ_CI_*`, `PQ_CFG*`, `PQ_ARUSER_31_11_*`, `PQ_STS*`.
- Completion queues: `CQ_CFG*`, `CQ_ARUSER_31_11_*`, `CQ_STS*`, `CQ_PTR_{LO,HI}_*`, `CQ_TSIZE_*`, `CQ_CTL_*`, status mirrors, `CQ_IFIFO_CNT_*`.
- Command processor resources: `CP_MSG_BASE{0..3}_ADDR_*`, `CP_LDMA_*_OFFSET_*`, `CP_FENCE{0..3}_{RDATA,CNT}_*`, `CP_STS_*`, `CP_CURRENT_INST_*`, `CP_BARRIER_CFG_*`, `CP_DBG_0_*`, `CP_ARUSER_31_11_*`, `CP_AWUSER_31_11_*`.
- Arbitration and shaping: `ARB_*`, `CGM_*`, `LOCAL_RANGE_*`, `CSMR_STRICT_PRIO_CFG`, `HBW_RD_RATE_LIM_CFG_*`, `LBW_WR_RATE_LIM_CFG_*`, `IND_GW_APB_*`.

The symbol inventory indicates the same standard `QMAN` topology used by other DMA queue managers: multiple PQ contexts, five CQ/CP contexts, four fence banks, and a large arbitration credit table.

## Control flow
No executable code exists here, but the register layout implies the following flow.

1. Program global configuration, security properties, and cache/user defaults.
2. Configure producer queues and submit work through their index registers.
3. Configure completion queues and consume hardware-written completion records.
4. Use command-processor message/fence/barrier registers to coordinate DMA4 internal command handling.
5. Monitor arbitration, congestion, and error state to diagnose queue stalls or backpressure.

## Dependencies
The header depends on surrounding software for interpretation and use:

- MMIO helper code in the habanalabs driver.
- Queue-management logic that maps queue IDs to the numbered register banks.
- Field-level documentation outside this header.

## Integration points
`DMA4_QM` is the queue-facing front end of DMA4.

- It integrates with DMA4 descriptor submission and completion service paths.
- It exposes synchronization points through fence and barrier registers for software or firmware orchestrators.
- It ties DMA4 into global bandwidth and arbitration policy via `ARB_*`, `CGM_*`, and rate-limit registers.

Its queue-manager base starts at `0x588000`.

## Risks
- The file’s repetition makes it easy to confuse writable control registers with status mirrors that use nearly identical names.
- If software assumes every CQ/CP index is active without checking higher-level configuration, it can program unused contexts incorrectly.
- Arbitration and local-range registers can alter visibility and fairness in non-obvious ways.
- Error capture is split across global and arbitration regions, so diagnosis code must read multiple families to avoid partial conclusions.

## Test/build signals
- Build signal: constant-only header with no special compilation requirements.
- Structure signal: the offset families are regular and match the generated `QMAN` template used by the other DMA queue-manager headers.
- Runtime signal: correct integration should show `PQ_PI`/`PQ_CI` movement, active completion status, and idle error registers after initialization.
