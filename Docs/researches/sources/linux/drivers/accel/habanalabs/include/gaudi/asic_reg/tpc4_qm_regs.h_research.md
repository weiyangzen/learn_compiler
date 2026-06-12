# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc4_qm_regs.h

## Purpose
This header is an auto-generated register map for the Gaudi `TPC4_QM` block, identified as `QMAN` in the banner. Its purpose is to name the MMIO offsets used to control the queue manager attached to TPC4, including global policy, producer queues, completion queues, command-processor messaging, arbitration, rate limiting, and error reporting.

## Important APIs/data structures
There are no functions or structs. The API is a large set of address macros grouped by queue-manager subsystem.

Key register families:
- Global control/status: `mmTPC4_QM_GLBL_CFG*`, `GLBL_PROT`, `GLBL_ERR_CFG`, `GLBL_SECURE_PROPS_*`, `GLBL_NON_SECURE_PROPS_*`, `GLBL_STS*`, `GLBL_MSG_EN_*`, `GLBL_AXCACHE`, `GLBL_ERR_ADDR_*`, `GLBL_ERR_WDATA`, `GLBL_MEM_INIT_BUSY`.
- Producer queues: `PQ_BASE_{LO,HI}_<0..3>`, `PQ_SIZE_<0..3>`, `PQ_PI_<0..3>`, `PQ_CI_<0..3>`, `PQ_CFG0_<0..3>`, `PQ_CFG1_<0..3>`, `PQ_ARUSER_31_11_<0..3>`, `PQ_STS*_<0..3>`.
- Completion queues: `CQ_CFG0_<0..4>`, `CQ_CFG1_<0..4>`, `CQ_ARUSER_31_11_<0..4>`, `CQ_STS*_<0..4>`, `CQ_PTR_{LO,HI}_<0..4>`, `CQ_TSIZE_<0..4>`, `CQ_CTL_<0..4>`, plus mirrored `*_STS_*` and `CQ_IFIFO_CNT_<0..4>`.
- Command processor state: `CP_MSG_BASE{0..3}_ADDR_{LO,HI}_<0..4>`, `CP_LDMA_*`, `CP_FENCE{0..3}_{RDATA,CNT}_<0..4>`, `CP_STS_<0..4>`, `CP_CURRENT_INST_{LO,HI}_<0..4>`, `CP_BARRIER_CFG_<0..4>`, `CP_DBG_0_<0..4>`, `CP_ARUSER_31_11_<0..4>`, `CP_AWUSER_31_11_<0..4>`.
- Arbiter controls: `ARB_CFG_*`, `ARB_CHOISE_Q_PUSH`, `ARB_WRR_WEIGHT_*`, `ARB_MST_AVAIL_CRED_*`, `ARB_MST_CRED_INC`, `ARB_MST_CHOISE_PUSH_OFST_*`, `ARB_SLV_*`, `ARB_MSG_*`, `ARB_BASE_*`, `ARB_STATE_STS`, `ARB_ERR_*`, `ARB_MST_CRED_STS_*`.
- Miscellaneous fabric control: `CGM_*`, `LOCAL_RANGE_*`, `CSMR_STRICT_PRIO_CFG`, `HBW_RD_RATE_LIM_CFG_*`, `LBW_WR_RATE_LIM_CFG_*`, `IND_GW_APB_*`.

The indexed families imply 4 producer queues, 5 completion/CP contexts, and 32 master-credit slots in the arbitration block.

## Control flow
This file has no C control flow. The register naming suggests a queue-manager execution flow:
1. Configure global security/protection/error behavior through `GLBL_*`.
2. Initialize producer queues with base addresses, sizes, and queue configuration in `PQ_*`.
3. Initialize completion queues with pointer, transfer-size, and control registers in `CQ_*`.
4. Configure command-processor message buffers, DMA offsets, barriers, fences, and access attributes in `CP_*`.
5. Enable arbitration and tune fairness/credits through `ARB_*`, then allow queue traffic to progress.
6. Poll or interrupt on `PQ_STS*`, `CQ_STS*`, `CP_STS_*`, `ARB_STATE_STS`, and global error registers.

## Dependencies
- Include guard `ASIC_REG_TPC4_QM_REGS_H_`.
- External queue-manager driver logic must supply the meaning of fields, ring formats, fence semantics, and MMIO access routines.
- As an auto-generated header, it depends on external hardware register descriptions and generation tooling rather than handwritten source logic.

## Integration points
Based on symbol names alone, this header integrates with:
- Submission code that manages producer rings through `PQ_*`.
- Completion handling code that advances `CQ_*` pointers and consumes CQ status.
- Firmware or low-level driver logic that uses the embedded command processor via `CP_*`.
- Scheduler/arbitration policy code through `ARB_*`, rate limiting, and strict-priority configuration.
- Security/isolation code through `GLBL_SECURE_PROPS_*`, `GLBL_NON_SECURE_PROPS_*`, `GLBL_PROT`, and per-queue/user attribute registers.
- Error handling and diagnostics through `GLBL_ERR_*`, `ARB_ERR_*`, `CP_DBG_*`, and indirect APB gateway registers.

## Risks
- The header provides only offsets, not field definitions, so any consumer must rely on additional knowledge for bit programming.
- Queue-related off-by-one mistakes are plausible because the block mixes 4-entry PQ families with 5-entry CQ/CP families.
- Arbitration and security registers are numerous and similarly named; incorrect indexing could cause subtle starvation or protection faults.
- The spelling variants such as `CHOISE` and `MEM_INIT_BUSY` reflect hardware naming, so downstream code must use exact macro names rather than normalized expectations.
- Because this is TPC4-specific, generic QM code must isolate the base instance carefully.

## Test/build signals
- Build signal: inclusion/compilation checks only validate macro syntax and guard correctness.
- Structural signal: contiguous, repeated queue families indicate internally consistent generation.
- Runtime signal would come from external integration tests that create PQ/CQ rings, submit work, observe CP fence counters, validate arbiter credits, and force global/arbiter error paths.
