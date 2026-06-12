# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/dma6_qm_regs.h

## Purpose
This file defines the `DMA6_QM` queue-manager register offsets for Gaudi. It gives software the constants needed to control DMA6 submission queues, completion queues, command-processor resources, arbitration policy, and debugging paths.

## Important APIs/data structures
The header’s macro families expose the queue-manager hardware interface.

- Global/protection/error registers: `mmDMA6_QM_GLBL_CFG*`, `GLBL_PROT`, `GLBL_ERR_CFG`, `GLBL_SECURE_PROPS_*`, `GLBL_NON_SECURE_PROPS_*`, `GLBL_STS*`, `GLBL_MSG_EN_*`, `GLBL_AXCACHE`, `GLBL_ERR_ADDR_*`, `GLBL_ERR_WDATA`, `GLBL_MEM_INIT_BUSY`.
- Producer queue registers: `PQ_BASE_{LO,HI}_*`, `PQ_SIZE_*`, `PQ_PI_*`, `PQ_CI_*`, `PQ_CFG*`, `PQ_ARUSER_31_11_*`, `PQ_STS*`.
- Completion queue registers: `CQ_CFG*`, `CQ_ARUSER_31_11_*`, `CQ_STS*`, `CQ_PTR_{LO,HI}_*`, `CQ_TSIZE_*`, `CQ_CTL_*`, mirrored status views, `CQ_IFIFO_CNT_*`.
- Command processor/fencing registers: `CP_MSG_BASE{0..3}_ADDR_*`, `CP_LDMA_*_OFFSET_*`, `CP_FENCE{0..3}_{RDATA,CNT}_*`, `CP_STS_*`, `CP_CURRENT_INST_*`, `CP_BARRIER_CFG_*`, `CP_DBG_0_*`, `CP_ARUSER_31_11_*`, `CP_AWUSER_31_11_*`.
- Arbitration/congestion/rate control: `ARB_*`, `CGM_*`, `LOCAL_RANGE_*`, `CSMR_STRICT_PRIO_CFG`, `HBW_RD_RATE_LIM_CFG_*`, `LBW_WR_RATE_LIM_CFG_*`, `IND_GW_APB_*`.

## Control flow
The layout suggests the standard queue-manager lifecycle.

1. Initialize global state, protection, and security properties.
2. Configure producer queues and submit work by updating their indices.
3. Set up completion queues so DMA6 completions can be written and consumed.
4. Use command-processor message, fence, and barrier registers to coordinate ordered execution and internal LDMA behavior.
5. Apply arbitration and bandwidth policy, then monitor status, congestion, and error registers.

## Dependencies
This file depends on surrounding infrastructure rather than code in the header itself.

- MMIO read/write helpers for the DMA6 queue-manager base.
- Driver logic that maps queue IDs and CP/CQ slots to the indexed registers.
- Hardware-level field semantics defined outside the header.

## Integration points
`DMA6_QM` is the software-facing dispatch block for DMA6.

- It integrates with DMA6 work submission and completion handling.
- It complements `DMA6_CORE`, which should execute the queued work.
- It exposes arbitration and rate-limit controls that platform software can use to balance DMA6 against other engines.
- Its indirect gateway block provides a side channel for APB-style register access or diagnostics.

Its register base starts at `0x5C8000`.

## Risks
- Highly repetitive indexed registers increase the chance of addressing the wrong queue or context.
- Queue-manager state spans control and status mirrors; misuse can lead to stale or misleading software accounting.
- Fence and barrier misuse can create head-of-line blocking that looks like engine failure even when the core is healthy.
- The presence of local-range and security registers implies addressability constraints that generic queue code must respect.

## Test/build signals
- Build signal: plain macro definitions with no dependency on types or helper macros.
- Consistency signal: same `QMAN` block inventory and ordering as the other DMA queue-manager headers.
- Runtime signal: working DMA6 queue management should show initialized memory, active producer/completion progress, and no persistent global/arbitration errors.
