# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc6_qm_regs.h

## Purpose
This header is the auto-generated register map for the Gaudi `TPC6_QM` queue manager. It provides the symbolic MMIO offsets needed to control the TPC6 submission/scheduling path, including global queue-manager settings, producer/completion queues, command-processor resources, arbitration state, bandwidth controls, and fault-reporting registers.

## Important APIs/data structures
There are no functions or data structures beyond macro constants.

Core register families:
- Global queue-manager configuration: `mmTPC6_QM_GLBL_CFG0`, `GLBL_CFG1`, `GLBL_PROT`, `GLBL_ERR_CFG`, `GLBL_SECURE_PROPS_*`, `GLBL_NON_SECURE_PROPS_*`, `GLBL_STS*`, `GLBL_MSG_EN_*`, `GLBL_AXCACHE`, `GLBL_ERR_ADDR_*`, `GLBL_ERR_WDATA`, `GLBL_MEM_INIT_BUSY`.
- Producer queue management: `PQ_BASE_{LO,HI}_<0..3>`, `PQ_SIZE_<0..3>`, `PQ_PI_<0..3>`, `PQ_CI_<0..3>`, `PQ_CFG0_<0..3>`, `PQ_CFG1_<0..3>`, `PQ_ARUSER_31_11_<0..3>`, `PQ_STS0_<0..3>`, `PQ_STS1_<0..3>`.
- Completion queue management: `CQ_CFG0_<0..4>`, `CQ_CFG1_<0..4>`, `CQ_ARUSER_31_11_<0..4>`, `CQ_STS0_<0..4>`, `CQ_STS1_<0..4>`, `CQ_PTR_{LO,HI}_<0..4>`, `CQ_TSIZE_<0..4>`, `CQ_CTL_<0..4>`, `CQ_*_STS_*`, and `CQ_IFIFO_CNT_<0..4>`.
- Command processor resources: `CP_MSG_BASE{0..3}_ADDR_{LO,HI}_<0..4>`, `CP_LDMA_*`, `CP_FENCE{0..3}_{RDATA,CNT}_<0..4>`, `CP_STS_<0..4>`, `CP_CURRENT_INST_{LO,HI}_<0..4>`, `CP_BARRIER_CFG_<0..4>`, `CP_DBG_0_<0..4>`, `CP_ARUSER_31_11_<0..4>`, `CP_AWUSER_31_11_<0..4>`.
- Arbitration and QoS: `ARB_CFG_*`, `ARB_WRR_WEIGHT_*`, `ARB_MST_AVAIL_CRED_*`, `ARB_MST_CRED_INC`, `ARB_MST_CHOISE_PUSH_OFST_*`, `ARB_SLV_*`, `ARB_MSG_*`, `ARB_BASE_*`, `ARB_STATE_STS`, `ARB_ERR_*`, `ARB_MST_CRED_STS_*`, `CGM_*`, `LOCAL_RANGE_*`, `CSMR_STRICT_PRIO_CFG`, `HBW_RD_RATE_LIM_CFG_*`, `LBW_WR_RATE_LIM_CFG_*`, `IND_GW_APB_*`.

The naming and indexing match the TPC4_QM and TPC5_QM files, indicating a replicated QMAN design per TPC instance.

## Control flow
This header contains no C logic. The inferred hardware interaction flow is:
1. Set global queue-manager protection, security, and error handling through `GLBL_*`.
2. Initialize producer queues with ring base addresses, sizes, and PI/CI state.
3. Initialize completion queues with destination pointers, sizes, and control bits.
4. Configure command-processor message bases, local DMA offsets, fences, barriers, and access attributes.
5. Tune arbitration and bandwidth behavior with `ARB_*`, `CGM_*`, and rate-limit registers.
6. Monitor queue progress and diagnose issues using `PQ_STS*`, `CQ_STS*`, `CP_STS_*`, `ARB_STATE_STS`, and `GLBL_ERR_*`.

## Dependencies
- Include guard `ASIC_REG_TPC6_QM_REGS_H_`.
- External driver logic must define field encodings, ownership rules, and MMIO access methods.
- The file depends on external hardware register metadata and generation tooling.

## Integration points
- Submission paths integrate with `PQ_*` for work-queue production.
- Completion processing integrates with `CQ_*` for result/event consumption.
- Low-level execution sequencing integrates with `CP_*` for message, DMA, and fence management.
- System arbitration/QoS configuration integrates with `ARB_*`, `CGM_*`, local-range, and rate-limiting registers.
- Fault handling and diagnostics integrate with `GLBL_ERR_*`, `ARB_ERR_*`, `CP_DBG_*`, and the indirect APB gateway block.

## Risks
- Lack of bitfield definitions means this header alone is insufficient for safe register programming.
- Multiple indexed queue/context families increase the chance of writing a correct value to the wrong slot.
- Arbitration-credit misconfiguration can create silent throughput or forward-progress failures.
- As with sibling QM headers, macro spellings intentionally mirror hardware names, including nonstandard tokens such as `CHOISE`.
- TPC6-specific addresses prevent transparent reuse without an explicit instance-selection layer.

## Test/build signals
- Build signal: successful preprocessing/compilation only confirms syntactic validity.
- Consistency signal: the repeated queue, CP, and arbiter blocks indicate a systematic generator output.
- Runtime validation requires external tests that configure TPC6 queue rings, submit work, inspect CQ and fence progress, exercise arbiter state, and observe error reporting behavior.
