# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_edma0_qm_masks.h

## Purpose
This header defines the bitfields for the `DCORE0_EDMA0_QM` queue-manager (`QMAN`) register bank. It covers global enable/stop/error policy, producer/completion queue layout, command processor messaging and fences, arbitration credits and weighting, ARC completion queues, address overrides, SEI/error capture, indirect gateway APB access, and performance counters.

## Important APIs/data structures
- Global control: `DCORE0_EDMA0_QM_GLBL_CFG*`, `GLBL_ERR_CFG*`, `GLBL_AXCACHE`, `GLBL_PROT`, `GLBL_STS*`, `GLBL_ERR_STS_*`, `GLBL_ERR_MSG_EN_*`.
- Producer/completion queues: `PQ_BASE_*`, `PQ_SIZE_*`, `PQ_PI_*`, `PQ_CI_*`, `PQ_CFG*`, `PQ_STS*`, `CQ_CFG*`, `CQ_STS*`, `CQ_PTR_*`, `CQ_TSIZE_*`, `CQ_CTL_*`, `CQ_IFIFO_STS_*`.
- Command processor: `CP_MSG_BASE*`, `CP_FENCE*`, `CP_BARRIER_CFG`, `CP_LDMA_*_OFFSET`, `CP_STS_*`, `CP_CURRENT_INST_*`, `CP_PRED*`, `CP_DBG_0_*`, `CP_CPDMA_UP_CRED_*`, `CP_IN_DATA_*`.
- PQC and arbitration: `PQC_*`, `ARB_MASK`, `ARB_CFG_*`, `ARB_WRR_WEIGHT_*`, `ARB_MST_AVAIL_CRED_*`, `ARB_MST_CHOICE_PUSH_OFST_*`, `ARB_*_STS`, `ARB_ERR_*`.
- ARC CQ and address overrides: `ARC_CQ_*`, `CP_WR_ARC_ADDR_*`, `*_MSG_BASE_*`, `ADDR_OVRD`, `CP_CFG`, `CP_EXT_SWITCH`, `ENGINE_BASE_ADDR_*`, `QM_BASE_ADDR_*`.
- Error/perf/observability: `SEI_STATUS`, `SEI_MASK`, `GLBL_ERR_ADDR_*`, `GLBL_ERR_WDATA`, `L2H_*`, `LOCAL_RANGE_*`, `IND_GW_APB_*`, `PERF_CNT_*`.

## Control flow
Expected runtime pattern:
1. Enable global queue-manager functionality and initialize PQ/CQ rings.
2. Configure command-processor message/fence storage and ARC completion queues.
3. Tune arbitration weights, credits, and secure/non-secure push behavior.
4. Observe error, SEI, and performance counters while traffic runs.

## Dependencies
- Register offsets live in `dcore0_edma0_qm_regs.h`.
- ARC auxiliary state is split into `dcore0_edma0_qm_arc_aux_regs.h`.
- Non-secure AXUSER attributes use `dcore0_edma0_qm_axuser_nonsecured_regs.h`.

## Integration points
- EDMA0 queue submission, completion handling, and command-processor orchestration.
- Firmware/driver coordination around ARC-owned completion queues.
- Performance tuning of arbitration and queue sizing.

## Risks
- This is the densest header in the subset; broad direct use without wrapper helpers will be fragile.
- Queue, command-processor, and arbitration state all coexist here, making partial reset/recovery tricky.
- The many repeated indexed fields make off-by-one queue selection errors likely.

## Test/build signals
- Build signal: compile-time macro resolution.
- Runtime signal: PQ/CQ initialization, CP fence progression, arbitration fairness, and performance counters.
- Error-injection tests should validate `GLBL_ERR_*`, `SEI_*`, and dropped-message/arbitration diagnostics.
