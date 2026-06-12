# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc0_qm_regs.h

## Purpose
This auto-generated header defines the MMIO address map for the `TPC0_QM` queue-manager block on Gaudi. It is the address-level companion to `tpc0_qm_masks.h`, covering everything from global QM control through producer queues, completion queues, command-processor state, arbitration, clock gating, local-range/rate-limit controls, indirect APB gateway registers, and error capture registers.

## Important APIs/Data Structures
The main API is the `mmTPC0_QM_*` macro namespace. The register map is organized into clear families:

- Global registers at the front of the block:
  - `mmTPC0_QM_GLBL_CFG0`, `GLBL_CFG1`, `GLBL_PROT`, `GLBL_ERR_CFG`
  - secure and non-secure property registers `0..4`
  - `GLBL_STS0`, `GLBL_STS1_0..4`, `GLBL_MSG_EN_0..4`
- Producer queues:
  - `PQ_BASE_LO_0..3`, `PQ_BASE_HI_0..3`, `PQ_SIZE_0..3`
  - `PQ_PI_0..3`, `PQ_CI_0..3`
  - `PQ_CFG0_0..3`, `PQ_CFG1_0..3`
  - `PQ_ARUSER_31_11_0..3`
  - `PQ_STS0_0..3`, `PQ_STS1_0..3`
- Completion queues:
  - `CQ_CFG0_0..4`, `CQ_CFG1_0..4`, `CQ_ARUSER_31_11_0..4`
  - `CQ_STS0_0..4`, `CQ_STS1_0..4`
  - `CQ_PTR_LO/HI_0..4`, `CQ_TSIZE_0..4`, `CQ_CTL_0..4`
  - shadow/status mirrors `CQ_PTR_*_STS_0..4`, `CQ_TSIZE_STS_0..4`, `CQ_CTL_STS_0..4`
  - `CQ_IFIFO_CNT_0..4`
- Command processor:
  - message base address banks `CP_MSG_BASE{0,1,2,3}_ADDR_{LO,HI}_0..4`
  - LDMA offsets `_0..4`
  - fence read-data/count registers for four fences across five contexts
  - `CP_STS_0..4`, `CP_CURRENT_INST_LO/HI_0..4`
  - `CP_BARRIER_CFG_0..4`, `CP_DBG_0_0..4`
  - `CP_ARUSER_31_11_0..4`, `CP_AWUSER_31_11_0..4`
- Arbiter and back-end controls:
  - `ARB_CFG_*`, WRR weights, master available-credit arrays `0..31`, credit status arrays `0..31`
  - choice-push and master/slave offset controls
  - message attribute/base/status/error registers
  - `CGM_*`, `LOCAL_RANGE_*`, `CSMR_STRICT_PRIO_CFG`, `HBW_*`, `LBW_*`, `GLBL_AXCACHE`
  - `IND_GW_APB_*` and global error/memory-init registers

The repeated index ranges imply several underlying array-like hardware structures: 4 PQ instances, 5 CQ/CP contexts, 4 fence lanes, and 32 arbitration-credit slots.

## Control Flow
The header contains no executable code, but its ordering suggests how software stages the queue manager:

1. Initialize global control, protection, and error behavior.
2. Provision PQ rings, then CQ rings, using the grouped queue-specific address families.
3. Program CP message buffers, DMA offsets, barriers, and fences for each CP context.
4. Enable and tune the arbiter with weights, credits, and downstream message attributes.
5. Configure optional back-end behaviors such as clock gating, local range, AXI cache bits, rate limits, and indirect APB access.
6. Poll the nearby status registers and error-capture registers during normal operation or recovery.

The contiguous address layout within each family is strong evidence that consumers can iterate over indexed instances instead of hardcoding every register access separately.

## Dependencies
- Depends on `tpc0_qm_masks.h` for all field encodings.
- Depends on surrounding MMIO infrastructure to map these offsets into actual reads and writes.
- Integrates conceptually with the `TPC0_CFG` address block because the QM is one dispatch/control path for TPC execution, although this header itself contains only QM addresses.

## Integration Points
- PQ/CQ/CP register families connect the QM to software-managed submission/completion rings and in-flight command state.
- ARB, rate-limit, and AXCACHE registers connect the QM to broader memory-system and bandwidth-management policy.
- Security-property, ARUSER, and AWUSER registers connect the QM to address-space and transaction-attribute propagation.
- Error-address/data registers provide an integration point for diagnostics, fault reporting, and postmortem inspection.
- `IND_GW_APB_*` provides an alternate access path that likely bridges to other register spaces or domains.

## Risks
- The block is large enough that using the wrong index family can produce subtle misrouting rather than immediate failure.
- Register arrays are not uniform across subsystems: PQ has 4 instances while CQ and CP expose 5, so generic iteration code must not assume one shared count.
- The address map mixes configuration and status shadows closely; accidental writes to live control registers when intending to read status are plausible in low-level code.
- The long contiguous `ARB_MST_*_0..31` ranges are especially vulnerable to off-by-one iteration bugs.
- As an auto-generated file, any divergence between this map and the paired masks header would be hard to spot manually and would likely surface only at runtime.

## Test/Build Signals
- Build signal: successful inclusion proves only macro syntax and naming stability.
- Structural signal: queue-family counts are visible directly in the map and should align with expectations from the paired masks file: 4 PQs, 5 CQs, 5 CP contexts, and 32 arbiter master slots.
- Runtime signal: useful validation would come from successful ring operation, fence progress, stable arbiter credit accounting, and clean global/arbiter error status when these addresses are exercised by driver code.
