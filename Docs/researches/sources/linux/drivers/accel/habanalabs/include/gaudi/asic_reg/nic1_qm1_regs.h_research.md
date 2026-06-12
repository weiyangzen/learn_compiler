# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/nic1_qm1_regs.h

## Purpose
This header is the auto-generated MMIO register definition file for the Gaudi `NIC1_QM1` queue manager. It serves the same role as the `QM0` variant, but for the second queue-manager instance attached to `NIC1`. Its macros map symbolic register identifiers onto a register window rooted at `0xD22000` and ending at `0xD22D00`, allowing driver code to target this exact hardware aperture.

## Important APIs/Data Structures
The file exports a macro-only register taxonomy:

- Global block registers: `GLBL_CFG0`, `GLBL_CFG1`, `GLBL_PROT`, `GLBL_ERR_CFG`, `GLBL_SECURE_PROPS_0..4`, `GLBL_NON_SECURE_PROPS_0..4`, `GLBL_STS0`, `GLBL_STS1_0..4`, `GLBL_MSG_EN_0..4`, `GLBL_AXCACHE`, `GLBL_ERR_ADDR_LO`, `GLBL_ERR_ADDR_HI`, `GLBL_ERR_WDATA`, `GLBL_MEM_INIT_BUSY`.
- Four producer queues: every lane has `PQ_BASE_LO`, `PQ_BASE_HI`, `PQ_SIZE`, `PQ_PI`, `PQ_CI`, `PQ_CFG0`, `PQ_CFG1`, `PQ_ARUSER_31_11`, `PQ_STS0`, and `PQ_STS1`.
- Five completion queues: each lane exposes `CQ_CFG0`, `CQ_CFG1`, `CQ_ARUSER_31_11`, `CQ_STS0`, `CQ_STS1`, `CQ_PTR_LO`, `CQ_PTR_HI`, `CQ_TSIZE`, `CQ_CTL`, and shadow/status mirrors such as `CQ_PTR_LO_STS` and `CQ_CTL_STS`, plus `CQ_IFIFO_CNT`.
- Command processor state: `CP_MSG_BASE{0..3}_ADDR_{LO,HI}`, `CP_LDMA_TSIZE_OFFSET`, `CP_LDMA_SRC_BASE_LO_OFFSET`, `CP_LDMA_DST_BASE_LO_OFFSET`, `CP_FENCE{0..3}_{RDATA,CNT}`, `CP_STS`, `CP_CURRENT_INST_{LO,HI}`, `CP_BARRIER_CFG`, `CP_DBG_0`, `CP_ARUSER_31_11`, `CP_AWUSER_31_11`.
- Arbitration state: `ARB_CFG_0`, `ARB_CFG_1`, `ARB_CHOISE_Q_PUSH`, `ARB_WRR_WEIGHT_0..3`, `ARB_MST_AVAIL_CRED_0..31`, `ARB_MST_CRED_INC`, `ARB_MST_CHOISE_PUSH_OFST_0..31`, `ARB_SLV_MASTER_INC_CRED_OFST`, `ARB_MST_SLAVE_EN`, `ARB_MST_QUIET_PER`, `ARB_SLV_CHOISE_WDT`, `ARB_SLV_ID`, `ARB_MSG_MAX_INFLIGHT`, `ARB_MSG_AWUSER_*`, `ARB_BASE_*`, status registers, and error reporting.
- Rate/fabric helpers: `CGM_CFG`, `CGM_STS`, `CGM_CFG1`, `LOCAL_RANGE_BASE`, `LOCAL_RANGE_SIZE`, `CSMR_STRICT_PRIO_CFG`, `HBW_RD_RATE_LIM_CFG_*`, `LBW_WR_RATE_LIM_CFG_*`, `IND_GW_APB_*`.

## Control Flow
This header encodes no branches or functions, but it clearly supports a staged hardware bring-up path:

1. Program block-wide mode, protection, and security properties via `GLBL_*`.
2. Initialize the four producer queues with ring buffer addresses and sizes in `PQ_*`.
3. Initialize the five completion queues through `CQ_*`, including queue memory pointers and queue-control state.
4. Configure the command processor messaging and DMA offsets through `CP_*`.
5. Set arbitration weights, credits, and inflight limits with `ARB_*`.
6. Poll status, occupancy, and error registers during runtime.

The staged address layout mirrors this conceptual flow: configuration starts near the base of the aperture, command-processor state sits mid-block, and arbitration/rate-control registers appear in a later subrange beginning at `0xD22A00`.

## Dependencies
The header has no textual includes and no intra-project references in the listed source set. It depends only on being included by consumers that already know how to perform MMIO access. The exact semantic meaning of each field therefore lives outside this file, but the naming and offsets are the authoritative binding point for `NIC1_QM1`.

## Integration Points
- Low-level Gaudi driver paths that manage the `NIC1` second queue manager will include this file to reach the correct register offsets.
- Queue submission code integrates through the `PQ_*` macros, while completion handling integrates through the `CQ_*` family.
- Fence and barrier management logic integrates with `CP_FENCE*`, `CP_BARRIER_CFG_*`, and `CP_STS_*`.
- Traffic scheduling, fairness, and outstanding-message limits are controlled through the arbitration registers.
- Debug or service code can integrate with `IND_GW_APB_CFG`, `IND_GW_APB_WDATA`, `IND_GW_APB_RDATA`, and `IND_GW_APB_STATUS`.

## Risks
- This file is instance-specific. Accidentally substituting `NIC1_QM1` macros where `NIC1_QM0` or another NIC/QM instance is required would redirect MMIO to the wrong block.
- The macros provide no type safety, field masks, or comments, so misuse at call sites is easy.
- The presence of security, protection, and AXI user-property registers implies that register programming can influence trust boundaries; this header alone offers no safeguards.
- Because the file is generator output, downstream code should treat it as a stable interface artifact, not an editable logic source.
- The regular naming may tempt generic code generation, but not all dimensions match: producer queues are indexed `0..3`, while completion/CP lanes often run `0..4`.

## Test/Build Signals
- The include guard and pure macro content make preprocessing and compilation the only direct build signal.
- Address progression is regular and internally consistent, which is a useful sanity signal for the generated output.
- Runtime observation points exist in `GLBL_STS*`, `PQ_STS*`, `CQ_STS*`, `CP_STS_*`, `ARB_STATE_STS`, `ARB_ERR_*`, and `GLBL_MEM_INIT_BUSY`.
- Because the header itself has no executable statements, meaningful testing happens only when a driver uses these offsets against `NIC1_QM1` hardware or an equivalent register-model environment.
