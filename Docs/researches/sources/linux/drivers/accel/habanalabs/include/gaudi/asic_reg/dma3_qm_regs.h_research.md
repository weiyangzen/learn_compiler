# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/dma3_qm_regs.h

## Purpose
This header defines the `DMA3_QM` queue-manager register map. It exists to let the Gaudi driver configure DMA3 submission queues, completion queues, command-processor state, arbitration, and debug facilities through fixed MMIO offsets.

## Important APIs/data structures
The file is a macro-only hardware interface with several major register families.

- Global state: `mmDMA3_QM_GLBL_CFG*`, `GLBL_PROT`, `GLBL_ERR_CFG`, `GLBL_SECURE_PROPS_*`, `GLBL_NON_SECURE_PROPS_*`, `GLBL_STS*`, `GLBL_MSG_EN_*`, `GLBL_AXCACHE`, `GLBL_ERR_ADDR_*`, `GLBL_ERR_WDATA`, `GLBL_MEM_INIT_BUSY`.
- Producer queue programming: `PQ_BASE_{LO,HI}_*`, `PQ_SIZE_*`, `PQ_PI_*`, `PQ_CI_*`, `PQ_CFG0_*`, `PQ_CFG1_*`, `PQ_ARUSER_31_11_*`, `PQ_STS*`.
- Completion queue programming: `CQ_CFG*`, `CQ_ARUSER_31_11_*`, `CQ_STS*`, `CQ_PTR_{LO,HI}_*`, `CQ_TSIZE_*`, `CQ_CTL_*`, `CQ_*_STS_*`, `CQ_IFIFO_CNT_*`.
- Command processor registers: `CP_MSG_BASE{0..3}_ADDR_*`, `CP_LDMA_*_OFFSET_*`, `CP_FENCE{0..3}_{RDATA,CNT}_*`, `CP_STS_*`, `CP_CURRENT_INST_*`, `CP_BARRIER_CFG_*`, `CP_DBG_0_*`, `CP_ARUSER_31_11_*`, `CP_AWUSER_31_11_*`.
- Scheduling and diagnostics: `ARB_*`, `CGM_*`, `LOCAL_RANGE_*`, `CSMR_STRICT_PRIO_CFG`, `HBW_RD_RATE_LIM_CFG_*`, `LBW_WR_RATE_LIM_CFG_*`, `IND_GW_APB_*`.

The constant set is structurally identical to the other DMA queue-manager headers, implying DMA3 uses the standard Gaudi `QMAN` block template.

## Control flow
The header contains no logic, but it implies the following operational path.

1. Bring the queue manager out of reset-like initialization by watching `GLBL_MEM_INIT_BUSY` and programming global/security configuration.
2. Establish producer queue buffers and enable descriptor submission by updating `PQ_*`.
3. Set completion queue memory, sizing, and controls so software can observe DMA3 completions.
4. Configure command-processor message bases and fences for internal command sequencing.
5. Apply arbitration and bandwidth policy, then monitor error, credit, and congestion status.

## Dependencies
This header relies on external code for meaning:

- MMIO read/write helpers in the Gaudi driver.
- Queue-management software that knows how many PQ/CQ/CP contexts are active.
- Bitfield definitions or programming guidance outside this file for per-register contents.

## Integration points
`DMA3_QM` integrates with DMA3 work submission and completion service paths.

- It is the software-visible front end for getting work into the DMA3 engine.
- It exposes command-processor fence and barrier state that higher-level scheduler code can use for synchronization.
- It shares arbitration and rate-limiting concepts with the rest of the SoC interconnect, so policy code can tune DMA3 relative to other engines.

Its register base begins at `0x568000`, which separates this instance from DMA1/DMA2/DMA4-DMA6 while retaining the same layout.

## Risks
- Similar register names across PQ/CQ/CP/ARB regions make copy-paste mistakes between instances likely.
- Fence counters and barrier configuration suggest ordering-sensitive behavior; incorrect use can cause hung queues that present only as stalled status registers.
- The header offers security and AXI user controls without guardrails, so callers can create access violations or unexpected routing behavior.
- Large arbitration tables can hide engine-specific tuning mistakes because the file does not document legal values.

## Test/build signals
- Build signal: the file is straightforward macro data and should preprocess without issue.
- Consistency signal: address spacing and symbol families line up with the common `QMAN` prototype.
- Runtime signal: healthy use would produce advancing producer/completion state, changing `CP_STS_*` during execution, and inactive global/arbitration error status.
