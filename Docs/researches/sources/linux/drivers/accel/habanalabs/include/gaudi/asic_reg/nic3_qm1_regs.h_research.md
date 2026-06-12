# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/nic3_qm1_regs.h

## Purpose
This header is the generated register definition file for the Gaudi `NIC3_QM1` queue-manager block. It exposes symbolic constants for the second queue manager within `NIC3`, with register offsets spanning the aperture rooted at `0xDA2000` and reaching `0xDA2D00`. It is intended to be included by hardware-facing driver code rather than executed directly.

## Important APIs/Data Structures
The file models a queue-manager subsystem through macro families:

- Global state: `GLBL_CFG*`, `GLBL_PROT`, `GLBL_ERR_CFG`, `GLBL_SECURE_PROPS_*`, `GLBL_NON_SECURE_PROPS_*`, `GLBL_STS*`, `GLBL_MSG_EN_*`, `GLBL_AXCACHE`, `GLBL_ERR_ADDR_*`, `GLBL_ERR_WDATA`, `GLBL_MEM_INIT_BUSY`.
- Four producer queues: `PQ_BASE_{LO,HI}_0..3`, `PQ_SIZE_0..3`, `PQ_PI_0..3`, `PQ_CI_0..3`, `PQ_CFG0_0..3`, `PQ_CFG1_0..3`, `PQ_ARUSER_31_11_0..3`, `PQ_STS0_0..3`, `PQ_STS1_0..3`.
- Five completion queues: `CQ_CFG0_0..4`, `CQ_CFG1_0..4`, `CQ_ARUSER_31_11_0..4`, `CQ_STS0_0..4`, `CQ_STS1_0..4`, `CQ_PTR_{LO,HI}_0..4`, `CQ_TSIZE_0..4`, `CQ_CTL_0..4`, status mirrors, and `CQ_IFIFO_CNT_0..4`.
- Command-processor data path: `CP_MSG_BASE*`, `CP_LDMA_*`, `CP_FENCE*`, `CP_STS_*`, `CP_CURRENT_INST_*`, `CP_BARRIER_CFG_*`, `CP_DBG_0_*`, `CP_ARUSER_31_11_*`, and `CP_AWUSER_31_11_*`.
- Scheduler and fabric control: `ARB_*`, `CGM_*`, `LOCAL_RANGE_*`, `CSMR_STRICT_PRIO_CFG`, bandwidth limiters, and `IND_GW_APB_*`.

## Control Flow
The header contains no imperative control flow, but the organization implies one:

1. Apply global and security policy.
2. Define producer queue memory and behavior.
3. Define completion queue memory and behavior.
4. Configure command-processor message routing, DMA offsets, and fence/barrier tracking.
5. Adjust arbitration weights, credits, and inflight constraints.
6. Use status and error registers to monitor the live block.

The register-space segmentation reinforces that reading: queue and CP resources fill the lower offsets, and arbitration plus fabric-control registers appear in a later segment beginning at `0xDA2A00`.

## Dependencies
Within the permitted file set, this header is self-contained. It depends only on external driver code for meaning and use, especially code that couples these offsets to MMIO accessors and knows valid field encodings.

## Integration Points
- Initialization code for `NIC3_QM1` uses these macros as the authoritative register-address definitions.
- Queue submission and completion handling integrate through the `PQ_*` and `CQ_*` register banks.
- DMA/message/fence logic integrates through `CP_*`.
- Scheduling and bandwidth-management code integrates through `ARB_*`, `CGM_*`, and rate-limit registers.
- Debug and maintenance code can use the indirect APB gateway and the error/status registers.

## Risks
- The file offers no semantic documentation for bitfields, so consumers can compile yet still program the hardware incorrectly.
- The header is extremely similar to neighboring NIC/QM register maps; instance confusion is a realistic hazard.
- Typo-preserving names such as `CHOISE` and mixed lane cardinalities can trip up manually written generic helpers.
- Security and protection properties are surfaced as plain addresses only, which means policy-sensitive configuration errors are possible at call sites.
- As generated source, it is not a reliable place for human-maintained patches.

## Test/Build Signals
- A clean compile after inclusion is the main build signal.
- Regular address strides and complete coverage from global config through memory-init status are structural generation sanity signals.
- Runtime observability is available through global, queue, command-processor, arbitration, and indirect-gateway status registers.
- Practical validation requires integration testing or hardware bring-up that specifically exercises the `NIC3_QM1` register window.
