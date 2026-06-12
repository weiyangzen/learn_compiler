# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc5_qm_regs.h

## Purpose
This header is the auto-generated register map for the Gaudi `TPC5_QM` queue-manager block. It provides symbolic offsets for configuring and monitoring the TPC5 scheduling/submission machinery, including global state, producer queues, completion queues, the embedded command processor, arbitration, and fabric/error controls.

## Important APIs/data structures
The header exports only preprocessor constants.

Primary register families:
- Global queue-manager state: `mmTPC5_QM_GLBL_CFG0`, `GLBL_CFG1`, `GLBL_PROT`, `GLBL_ERR_CFG`, `GLBL_SECURE_PROPS_*`, `GLBL_NON_SECURE_PROPS_*`, `GLBL_STS*`, `GLBL_MSG_EN_*`, `GLBL_AXCACHE`, `GLBL_ERR_ADDR_*`, `GLBL_ERR_WDATA`, `GLBL_MEM_INIT_BUSY`.
- Producer queues: `PQ_BASE_{LO,HI}_<0..3>`, `PQ_SIZE_<0..3>`, `PQ_PI_<0..3>`, `PQ_CI_<0..3>`, `PQ_CFG0_<0..3>`, `PQ_CFG1_<0..3>`, `PQ_ARUSER_31_11_<0..3>`, `PQ_STS0_<0..3>`, `PQ_STS1_<0..3>`.
- Completion queues: `CQ_CFG0_<0..4>`, `CQ_CFG1_<0..4>`, `CQ_ARUSER_31_11_<0..4>`, `CQ_STS0_<0..4>`, `CQ_STS1_<0..4>`, `CQ_PTR_{LO,HI}_<0..4>`, `CQ_TSIZE_<0..4>`, `CQ_CTL_<0..4>`, plus `CQ_*_STS_*` mirrors and `CQ_IFIFO_CNT_<0..4>`.
- Command processor support: `CP_MSG_BASE{0..3}_ADDR_{LO,HI}_<0..4>`, `CP_LDMA_TSIZE_OFFSET_<0..4>`, `CP_LDMA_SRC_BASE_LO_OFFSET_<0..4>`, `CP_LDMA_DST_BASE_LO_OFFSET_<0..4>`, `CP_FENCE{0..3}_{RDATA,CNT}_<0..4>`, `CP_STS_<0..4>`, `CP_CURRENT_INST_{LO,HI}_<0..4>`, `CP_BARRIER_CFG_<0..4>`, `CP_DBG_0_<0..4>`, `CP_ARUSER_31_11_<0..4>`, `CP_AWUSER_31_11_<0..4>`.
- Arbiter and rate-control block: `ARB_CFG_*`, `ARB_WRR_WEIGHT_*`, `ARB_MST_AVAIL_CRED_*`, `ARB_MST_CRED_INC`, `ARB_MST_CHOISE_PUSH_OFST_*`, `ARB_SLV_*`, `ARB_MSG_*`, `ARB_BASE_*`, `ARB_STATE_STS`, `ARB_ERR_*`, `ARB_MST_CRED_STS_*`, `CGM_*`, `LOCAL_RANGE_*`, `CSMR_STRICT_PRIO_CFG`, `HBW_RD_RATE_LIM_CFG_*`, `LBW_WR_RATE_LIM_CFG_*`, and `IND_GW_APB_*`.

This macro set implies the same logical topology as TPC4_QM: 4 producer queues, 5 completion/CP contexts, and a 32-master arbiter credit table.

## Control flow
No software control flow is implemented here. The register map implies:
1. Set queue-manager global protection, security, and message policy.
2. Establish PQ ring locations, sizes, producer/consumer indices, and queue attributes.
3. Establish CQ ring locations and control registers for completion reporting.
4. Configure command-processor DMA/message/fence state for execution-side orchestration.
5. Tune arbitration and rate-limiting behavior through `ARB_*`, `CGM_*`, and bandwidth-limit registers.
6. Monitor status and errors across global, queue, command-processor, and arbiter domains.

## Dependencies
- Include guard `ASIC_REG_TPC5_QM_REGS_H_`.
- External code must interpret field encodings and perform MMIO access.
- The file depends on upstream auto-generation from hardware register descriptions.

## Integration points
- Queue submission logic integrates via `PQ_*`.
- Completion handling and interrupt/polling loops integrate via `CQ_*`.
- Command sequencing or firmware-coordination paths integrate via `CP_*`.
- System QoS, security, and arbitration layers integrate via `GLBL_*`, `ARB_*`, `CGM_*`, and rate-limit registers.
- Debug and fault-reporting paths integrate via `GLBL_ERR_*`, `ARB_ERR_*`, `CP_DBG_*`, and indirect APB gateway registers.

## Risks
- The header does not encode bitfields or ordering constraints, so safe use requires additional documentation or companion headers.
- Register families use similar names across multiple queue indices and subsystems; accidental use of the wrong queue/context index is a realistic bug source.
- The arbiter region is large and credit-oriented; programming errors there may present as starvation or deadlock rather than immediate faults.
- Exact macro spellings mirror hardware naming, including atypical tokens like `CHOISE`, so refactors that “correct” names would break consumers.
- TPC5-specific addresses mean generic QM code must select the correct per-instance base header.

## Test/build signals
- Build signal: the header should compile cleanly anywhere these macros are referenced.
- Structural signal: repeated indexed blocks and contiguous offsets suggest a consistent generation pass.
- Runtime signal would need queue-manager integration tests that submit PQ entries, observe CQ advancement, verify CP fence counts, and inject error conditions through the global/arbiter status paths.
