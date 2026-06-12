# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/dma2_qm_regs.h

## Purpose
This auto-generated header defines the full `DMA2_QM` queue-manager register map for Gaudi. It provides the MMIO offsets required to configure DMA2 queue submission, completion tracking, command processing, arbitration, congestion management, and low-level diagnostics.

## Important APIs/data structures
The file exports a large constant namespace that serves as the hardware API.

- Global and protection registers: `mmDMA2_QM_GLBL_CFG0`, `GLBL_CFG1`, `GLBL_PROT`, `GLBL_ERR_CFG`, `GLBL_SECURE_PROPS_*`, `GLBL_NON_SECURE_PROPS_*`, `GLBL_STS0`, `GLBL_STS1_*`, `GLBL_MSG_EN_*`, `GLBL_AXCACHE`, `GLBL_ERR_ADDR_*`, `GLBL_ERR_WDATA`, `GLBL_MEM_INIT_BUSY`.
- Producer queues: `PQ_BASE_{LO,HI}_*`, `PQ_SIZE_*`, `PQ_PI_*`, `PQ_CI_*`, `PQ_CFG{0,1}_*`, `PQ_ARUSER_31_11_*`, `PQ_STS{0,1}_*`.
- Completion queues: `CQ_CFG{0,1}_*`, `CQ_ARUSER_31_11_*`, `CQ_STS{0,1}_*`, `CQ_PTR_{LO,HI}_*`, `CQ_TSIZE_*`, `CQ_CTL_*`, mirrored `CQ_*_STS_*` views, and `CQ_IFIFO_CNT_*`.
- Command processor support: `CP_MSG_BASE{0..3}_ADDR_*`, `CP_LDMA_TSIZE_OFFSET_*`, `CP_LDMA_SRC_BASE_LO_OFFSET_*`, `CP_LDMA_DST_BASE_LO_OFFSET_*`, `CP_FENCE{0..3}_{RDATA,CNT}_*`, `CP_STS_*`, `CP_CURRENT_INST_*`, `CP_BARRIER_CFG_*`, `CP_DBG_0_*`, `CP_ARUSER_31_11_*`, `CP_AWUSER_31_11_*`.
- Arbitration/congestion/range control: `ARB_CFG_*`, `ARB_WRR_WEIGHT_*`, `ARB_MST_AVAIL_CRED_*`, `ARB_MST_CRED_INC`, `ARB_MST_CHOISE_PUSH_OFST_*`, `ARB_SLV_MASTER_INC_CRED_OFST`, `ARB_MST_SLAVE_EN`, `ARB_MST_QUIET_PER`, `ARB_SLV_CHOISE_WDT`, `ARB_SLV_ID`, `ARB_MSG_*`, `ARB_BASE_*`, `ARB_*_STS`, `ARB_ERR_*`, `ARB_MST_CRED_STS_*`, `CGM_CFG`, `CGM_STS`, `CGM_CFG1`, `LOCAL_RANGE_BASE`, `LOCAL_RANGE_SIZE`, `CSMR_STRICT_PRIO_CFG`, `HBW_RD_RATE_LIM_CFG_*`, `LBW_WR_RATE_LIM_CFG_*`, `IND_GW_APB_*`.

The indexed naming suggests four producer queues, five completion/CP contexts, four fence banks, and thirty-two arbitration master-credit slots.

## Control flow
There is no executable logic here, but the register clusters describe the intended queue-manager lifecycle.

1. Initialize global protection, cache, security, and message-enable settings.
2. Program producer queue memory windows and start posting work by advancing `PQ_PI_*`.
3. Configure completion queues so hardware can emit completion entries and software can track `CQ_PTR_*`, `CQ_TSIZE_*`, and status mirrors.
4. Set command-processor message bases, LDMA offsets, and fence/barrier state so internal DMA command streams execute in order.
5. Tune arbitration, bandwidth shaping, and local-range restrictions, then observe status/error/debug registers to maintain service health.

## Dependencies
The header itself has no direct includes beyond its guard, but functional use depends on:

- Driver MMIO accessors and queue-management logic for the Gaudi DMA2 engine.
- Software structures that map queue IDs and completion contexts onto the numbered register sets.
- Hardware documentation or generated metadata outside this file to interpret bitfields inside each register.

## Integration points
`DMA2_QM` sits between software work submission and the underlying DMA core.

- It feeds DMA2 work through producer queues and tracks completion through `CQ_*`.
- It cooperates with the DMA command processor using message-base and fence registers.
- It participates in systemwide fairness and bandwidth policy through the arbitration and rate-limit blocks.
- It exposes indirect gateway and debug hooks that firmware or driver diagnostics can use during bring-up and fault analysis.

The base address range starts at `0x548000`, preserving the same `QMAN` layout as the other DMA queue managers while identifying the DMA2 instance.

## Risks
- The file is large and purely declarative, so consumers can easily mix up similar register families such as `PQ_*`, `CQ_*`, and `CP_*`.
- Several blocks expose policy-sensitive knobs like secure properties, AXI user attributes, strict priority, and rate limiting; errors here can create correctness or fairness issues rather than obvious crashes.
- Arbitration credit tables and message registers are wide and repetitive, making index-selection bugs likely.
- Mirrored status registers can be misread as writable control registers if software relies only on naming conventions.

## Test/build signals
- Build signal: this is a macro-only header and should compile cleanly wherever the constants are referenced.
- Structural signal: the layout is internally regular and matches the other DMA queue-manager headers, which is a strong sign the generator emitted a consistent `QMAN` template.
- Runtime signal: correct integration should show queue indices moving, completion FIFOs draining, fence counters changing when command streams execute, and no persistent `ARB_ERR_*` or `GLBL_ERR_*` conditions.
