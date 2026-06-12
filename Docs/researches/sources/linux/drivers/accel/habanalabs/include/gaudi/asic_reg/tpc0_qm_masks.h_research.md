# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc0_qm_masks.h

## Purpose
This auto-generated header defines the bit-level contract for the `TPC0_QM` queue-manager register block. It describes how to pack and decode control, status, protection, queue, command-processor, arbitration, clock-gating, rate-limiting, indirect-gateway, and error-reporting registers for the TPC0 queue manager on Gaudi.

## Important APIs/Data Structures
The operative API is the macro set grouped by register family:

- Global control/status:
  - `TPC0_QM_GLBL_CFG0`, `GLBL_CFG1`, `GLBL_PROT`, `GLBL_ERR_CFG`
  - `GLBL_SECURE_PROPS_*`, `GLBL_NON_SECURE_PROPS_*`
  - `GLBL_STS0`, `GLBL_STS1_*`, `GLBL_MSG_EN_*`
- Producer queues (`PQ`, four instances inferred from `_0..3` register naming in the paired regs header):
  - base low/high, size, producer index, consumer index
  - `PQ_CFG0`, `PQ_CFG1`
  - `PQ_ARUSER_31_11`
  - `PQ_STS0`, `PQ_STS1`
- Completion queues (`CQ`, five instances inferred from `_0..4` naming):
  - `CQ_CFG0`, `CQ_CFG1`, `CQ_ARUSER_31_11`
  - `CQ_STS0`, `CQ_STS1`
  - pointer, transfer-size, control, and status-shadow registers
  - `CQ_IFIFO_CNT`
- Command processor (`CP`, also five instances):
  - message base addresses 0 through 3
  - LDMA size/source/destination offsets
  - fence read-data and fence counts for four fence slots
  - `CP_STS`, `CP_CURRENT_INST_*`, `CP_BARRIER_CFG`, `CP_DBG_0`
  - `CP_ARUSER_31_11`, `CP_AWUSER_31_11`
- Arbiter (`ARB`):
  - enable/type/config registers
  - weighted-round-robin weights
  - available credits and credit status for 32 masters
  - master/slave selection offsets
  - message attributes, base address, status, and error reporting
- Miscellaneous platform controls:
  - `CGM_*` clock-gating manager fields
  - `LOCAL_RANGE_*`
  - `CSMR_STRICT_PRIO_CFG`
  - `HBW_RD_RATE_LIM_CFG_*`, `LBW_WR_RATE_LIM_CFG_*`
  - `GLBL_AXCACHE`
  - `IND_GW_APB_*`
  - `GLBL_ERR_ADDR_*`, `GLBL_ERR_WDATA`, `GLBL_MEM_INIT_BUSY`

Notable field structures include ASID/MMBP security properties, credit limits, inflight counters, fence IDs, AXI user bits, and indirect gateway command/status bits.

## Control Flow
The file is declarative, but the field groups imply a queue-manager lifecycle:

1. Enable or stop PQ/CQ/CP engines via `GLBL_CFG0` and `GLBL_CFG1`.
2. Program security and protection attributes for secure and non-secure accesses.
3. Configure PQ and CQ rings by supplying bases, sizes, limits, and AXI user metadata.
4. Configure CP message buffers, DMA offsets, barrier guards, and fence resources.
5. Enable the arbiter, provision credits/weights, and connect message properties to downstream targets.
6. Poll status fields such as idle flags, read errors, buffer empty/busy bits, inflight counts, and memory-init busy indicators.
7. Use indirect APB gateway fields for sideband register access when direct programming is not the access path.

That is hardware control flow inferred from register naming, not executable C control flow inside the file.

## Dependencies
- Pairs with `tpc0_qm_regs.h`, which supplies the addresses for all fields described here.
- Depends on low-level driver code that composes values with these shifts and masks before issuing MMIO writes.
- Shares naming conventions with the `TPC0_CFG` block, especially around QM-mediated kernel configuration, so consumers likely coordinate the two blocks during dispatch.

## Integration Points
- Global enable, stop, flush, and idle/error fields integrate this block with queue-manager bring-up and recovery logic.
- `PQ_*`, `CQ_*`, and `CP_*` families integrate the queue manager with ring-buffer management and command execution.
- Security-property and AXI user fields integrate the QM with IOMMU/address-space selection and memory-attribute propagation.
- `ARB_*` families integrate the QM with downstream bandwidth arbitration and credit-based admission control.
- `IND_GW_APB_*` integrates the block with an indirect gateway path, suggesting debugging, maintenance, or cross-domain access scenarios.

## Risks
- The register families are numerous and similarly named, so mixing `PQ`, `CQ`, and `CP` fields is an obvious maintenance risk.
- Secure/non-secure property fields carry ASID and `MMBP` semantics; programming them incorrectly could route requests through the wrong protection domain.
- Credit, inflight, and fence counters are narrow enough to overflow or underflow, and the status/error fields explicitly expose those failure modes.
- Indirect APB access adds a second programming path; code must handle both readiness and error status or it can deadlock or silently fail.
- `ARB_*` configuration is broad and stateful. Incorrect weights, credits, or enable masks could create starvation or throughput collapse rather than immediate hard failure.

## Test/Build Signals
- Build signal: like the other auto-generated ASIC headers, this file is compile-time macro data only.
- Runtime signal: meaningful validation would come from queue-manager bring-up, queue traffic, fence progression, and absence of `GLBL_STS1_*` or `ARB_ERR_*` error indications.
- Consistency signal: the masks expose a coherent instance structure that should match the paired regs header counts, such as 4 PQs, 5 CQs, 5 CP contexts, 4 fence slots, and 32 arbiter credit entries.
