# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/dma1_qm_regs.h

## Purpose
This auto-generated header defines the Gaudi `DMA1_QM` queue-manager register map. It gives software the fixed MMIO offsets needed to configure DMA1 submission/completion queues, command processing state, arbitration, rate limiting, protection attributes, and diagnostic status.

## Important APIs/data structures
The file exports only preprocessor constants, but those constants form the register-level API for the DMA1 queue manager.

- Global control and protection: `mmDMA1_QM_GLBL_CFG0`, `GLBL_CFG1`, `GLBL_PROT`, `GLBL_ERR_CFG`, `GLBL_SECURE_PROPS_*`, `GLBL_NON_SECURE_PROPS_*`, `GLBL_STS*`, `GLBL_MSG_EN_*`, `GLBL_AXCACHE`, `GLBL_ERR_ADDR_*`, `GLBL_ERR_WDATA`, `GLBL_MEM_INIT_BUSY`.
- Producer queues: `mmDMA1_QM_PQ_BASE_*`, `PQ_SIZE_*`, `PQ_PI_*`, `PQ_CI_*`, `PQ_CFG0_*`, `PQ_CFG1_*`, `PQ_ARUSER_31_11_*`, `PQ_STS0_*`, `PQ_STS1_*`.
- Completion queues: `mmDMA1_QM_CQ_CFG*`, `CQ_ARUSER_31_11_*`, `CQ_STS*`, `CQ_PTR_*`, `CQ_TSIZE_*`, `CQ_CTL_*`, `CQ_*_STS_*`, `CQ_IFIFO_CNT_*`.
- Command processor state: `mmDMA1_QM_CP_MSG_BASE{0..3}_ADDR_*`, `CP_LDMA_*_OFFSET_*`, `CP_FENCE{0..3}_{RDATA,CNT}_*`, `CP_STS_*`, `CP_CURRENT_INST_*`, `CP_BARRIER_CFG_*`, `CP_DBG_0_*`, `CP_ARUSER_31_11_*`, `CP_AWUSER_31_11_*`.
- Arbitration and traffic shaping: `mmDMA1_QM_ARB_*`, `CGM_*`, `LOCAL_RANGE_*`, `CSMR_STRICT_PRIO_CFG`, `HBW_RD_RATE_LIM_CFG_*`, `LBW_WR_RATE_LIM_CFG_*`, `IND_GW_APB_*`.

The register naming shows repeated indexed resources: four producer queues, five completion/command-processing contexts, and wide arbitration credit tables.

## Control flow
There is no executable control flow in the header, but the register layout implies the runtime sequence used by a driver.

1. Program global mode, security, and cache/protection registers.
2. Initialize producer queue base/size/configuration registers, then move producer indices through `PQ_PI_*` while hardware reports consumption through `PQ_CI_*`.
3. Configure completion queue pointers and control state so completions can be written back and observed through `CQ_*` status registers.
4. Point command-processor message bases and LDMA offsets at descriptor/message regions, then use fence/barrier registers to coordinate execution ordering.
5. Observe arbitration, congestion, indirect gateway, and error-status registers to debug or throttle queue-manager activity.

## Dependencies
This header is self-contained aside from the include guard. Its practical dependencies are external:

- Driver MMIO helpers that consume `mmDMA1_QM_*` offsets.
- Gaudi queue-management code that understands the queue count and per-block register semantics.
- The generated hardware database that kept these offsets synchronized with the DMA1 queue-manager RTL.

## Integration points
`DMA1_QM` is the queue-management companion to the DMA engine, so these offsets integrate with code that:

- Builds DMA work descriptors and submits them through DMA1 producer queues.
- Services completion queues and command-processor fences.
- Applies secure/non-secure transaction attributes for DMA1 traffic.
- Coordinates arbitration and bandwidth policies relative to other Gaudi queue managers.

The base address range in this file starts at `0x528000`, distinguishing DMA1 from the other DMA queue-manager instances while preserving the same block structure.

## Risks
- The file is auto-generated and contains no semantic comments, so misuse is easy if software infers the wrong queue count or field meaning from names alone.
- The heavy use of indexed registers increases the chance of off-by-one programming mistakes between producer, completion, and command-processor contexts.
- Security and AXI user/property registers are exposed directly; incorrect programming can cause access-control faults that only surface through `GLBL_ERR_*` or arbitration error status.
- Indirect gateway and debug registers can be tempting to use in generic code paths even though they are usually bring-up or diagnosis oriented.

## Test/build signals
- Build signal: this header should compile anywhere a C preprocessor can expand constants; there are no types, macros with arguments, or inline functions to validate further.
- Consistency signal: the register families are internally regular and match the `QMAN` prototype layout used by sibling DMA queue-manager headers.
- Runtime validation would come from successful queue bring-up: producer/completion indices advancing, `CP_STS_*` and `CQ_STS*` reporting sane values, and `GLBL_MEM_INIT_BUSY` clearing after initialization.
