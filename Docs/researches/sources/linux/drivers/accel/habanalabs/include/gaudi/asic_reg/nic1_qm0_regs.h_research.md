# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/nic1_qm0_regs.h

## Purpose
This header is an auto-generated register map for the Gaudi `NIC1_QM0` queue-manager hardware block, labeled as `QMAN`. It contributes no executable logic; its job is to bind symbolic names such as `mmNIC1_QM0_GLBL_CFG0` to fixed MMIO offsets so low-level driver code can program the `NIC1` queue manager instance `QM0` without hard-coding raw addresses. The address space spans a block rooted at `0xD20000` and extends through `0xD20D00`, suggesting one contiguous register aperture for the full queue-management pipeline.

## Important APIs/Data Structures
The file exposes only C preprocessor macros. The macros still form an implicit data model for the hardware block:

- Global control and status registers: `GLBL_CFG*`, `GLBL_PROT`, `GLBL_ERR_CFG`, `GLBL_SECURE_PROPS_*`, `GLBL_NON_SECURE_PROPS_*`, `GLBL_STS*`, `GLBL_MSG_EN_*`, `GLBL_AXCACHE`, `GLBL_ERR_ADDR_*`, `GLBL_ERR_WDATA`, `GLBL_MEM_INIT_BUSY`.
- Producer queue registers for four queues: `PQ_BASE_{LO,HI}_0..3`, `PQ_SIZE_0..3`, `PQ_PI_0..3`, `PQ_CI_0..3`, `PQ_CFG0_0..3`, `PQ_CFG1_0..3`, `PQ_ARUSER_31_11_0..3`, `PQ_STS0_0..3`, `PQ_STS1_0..3`.
- Completion queue registers for five queues: `CQ_CFG0_0..4`, `CQ_CFG1_0..4`, `CQ_ARUSER_31_11_0..4`, `CQ_STS0_0..4`, `CQ_STS1_0..4`, `CQ_PTR_{LO,HI}_0..4`, `CQ_TSIZE_0..4`, `CQ_CTL_0..4`, mirrored `*_STS_*` registers, and `CQ_IFIFO_CNT_0..4`.
- Command-processor registers: `CP_MSG_BASE{0,1,2,3}_ADDR_{LO,HI}_0..4`, `CP_LDMA_*`, `CP_FENCE{0,1,2,3}_{RDATA,CNT}_0..4`, `CP_STS_0..4`, `CP_CURRENT_INST_{LO,HI}_0..4`, `CP_BARRIER_CFG_0..4`, `CP_DBG_0_0..4`, `CP_ARUSER_31_11_0..4`, `CP_AWUSER_31_11_0..4`.
- Arbitration and flow-control registers: `ARB_CFG_*`, `ARB_CHOISE_Q_PUSH`, `ARB_WRR_WEIGHT_0..3`, `ARB_MST_AVAIL_CRED_0..31`, `ARB_MST_CRED_INC`, `ARB_MST_CHOISE_PUSH_OFST_0..31`, `ARB_SLV_MASTER_INC_CRED_OFST`, `ARB_MST_SLAVE_EN`, `ARB_MST_QUIET_PER`, `ARB_SLV_CHOISE_WDT`, `ARB_SLV_ID`, `ARB_MSG_MAX_INFLIGHT`, `ARB_MSG_AWUSER_*`, `ARB_BASE_*`, `ARB_STATE_STS`, `ARB_CHOISE_FULLNESS_STS`, `ARB_MSG_STS`, `ARB_SLV_CHOISE_Q_HEAD`, `ARB_ERR_*`, `ARB_MST_CRED_STS_0..31`.
- Miscellaneous fabric and gateway control: `CGM_*`, `LOCAL_RANGE_*`, `CSMR_STRICT_PRIO_CFG`, `HBW_RD_RATE_LIM_CFG_*`, `LBW_WR_RATE_LIM_CFG_*`, `IND_GW_APB_*`.

## Control Flow
There is no software control flow in the header itself, but the register naming implies the hardware programming sequence expected from its consumers:

1. Global properties are configured first through the `GLBL_*` and security-property registers.
2. Producer queues are provisioned by setting base addresses, sizes, producer/consumer indices, and queue policy fields in the `PQ_*` banks.
3. Completion queues are configured separately with their own buffers, control fields, and status mirrors via the `CQ_*` banks.
4. The command processor is wired to message buffers, DMA offsets, and fence/barrier state through the `CP_*` registers.
5. Arbitration and credit scheduling are tuned with the `ARB_*` registers before live traffic is allowed to flow.
6. Runtime monitoring relies on `*_STS*`, `*_CNT*`, `GLBL_ERR_*`, and `IND_GW_APB_STATUS`.

The gap between the `CP_*` region ending near `0xD20440` and the `ARB_*` region starting at `0xD20A00` indicates the block is organized into subregions rather than a single flat queue table.

## Dependencies
Within the listed source set, this file is self-contained and depends only on the C preprocessor. It has no local includes and defines no structs, enums, or inline helpers. Its practical dependency is external: driver code must include this header and pair the symbolic offsets with MMIO read/write helpers.

## Integration Points
- Any Gaudi NIC driver code that targets the `NIC1` queue-manager `QM0` instance can use these macros as register offsets.
- The `PQ_*`, `CQ_*`, and `CP_*` groupings suggest integration with queue submission, completion handling, DMA/message dispatch, and fence synchronization logic.
- `IND_GW_APB_*` suggests a side path for indirect APB accesses, likely used by debug or maintenance flows.
- `GLBL_SECURE_PROPS_*`, `GLBL_NON_SECURE_PROPS_*`, and `ARB_MSG_AWUSER_*` indicate interaction with fabric security and AXI user-property programming.

## Risks
- The file is explicitly auto-generated and marked `DO NOT EDIT BELOW`, so manual edits are likely to be overwritten and would also risk drifting from hardware truth.
- Because it contains raw addresses only, any consumer that mixes this header with the wrong NIC/QM instance would program a different hardware block silently.
- The macros carry almost no semantic commentary. Misunderstanding queue counts is easy: the file exposes four producer queues but five completion-queue and command-processor lanes.
- Names such as `CHOISE` appear to preserve hardware-generation spelling. Consumer code must match the exact macro names despite the typo-like spelling.
- Security and protection registers are present but undocumented here; incorrect values could create access-control or isolation bugs that this header cannot prevent.

## Test/Build Signals
- Build signal: the header has standard include guards and plain `#define` constants, so successful inclusion by C compilation is the primary build-level validation.
- Consistency signal: the macros form dense, monotonic address runs with regular per-queue strides, which is a strong indicator that the generator emitted a coherent register map.
- Runtime signal: `GLBL_MEM_INIT_BUSY`, `GLBL_STS*`, `CQ_*_STS_*`, `CP_STS_*`, `ARB_STATE_STS`, and `ARB_ERR_*` provide observability hooks a driver could poll after programming.
- Since the file contains no code paths, there are no unit-test seams inside the header itself; validation depends on integration tests or bring-up code that exercises MMIO accesses against the `NIC1_QM0` block.
