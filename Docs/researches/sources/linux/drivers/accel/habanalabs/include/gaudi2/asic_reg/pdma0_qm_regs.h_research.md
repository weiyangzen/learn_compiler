# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_qm_regs.h

## Purpose
This header is the MMIO address map for the Gaudi2 `PDMA0_QM` queue-manager hardware block. It enumerates every register offset used to control queue-manager global state, producer/completion queues, command-processor execution, PQC buffering, arbitration, ARC queueing, error capture, indirect gateway access, and performance counters.

## Important APIs/data structures
- The core API is the register-name macro set `mmPDMA0_QM_*`.
- Global control/status registers include `GLBL_CFG*`, `GLBL_ERR_*`, `GLBL_AXCACHE`, and `GLBL_STS*`.
- Queue structures are represented as repeated macro families:
  - PQ rings: `PQ_BASE_*`, `PQ_SIZE_*`, `PQ_PI_*`, `PQ_CI_*`, `PQ_CFG*`, `PQ_STS*`.
  - CQ rings: `CQ_CFG*`, `CQ_STS*`, `CQ_PTR_*`, `CQ_TSIZE_*`, `CQ_CTL_*`, `CQ_IFIFO_STS_*`.
  - CP messaging/fence state: `CP_MSG_BASE*`, `CP_FENCE*_RDATA_*`, `CP_FENCE*_CNT_*`, `CP_STS_*`, `CP_CURRENT_INST_*`, `CP_PRED_*`, `CP_DBG_*`.
- PQC buffering and push-control registers include `PQC_HBW_BASE_*`, `PQC_LBW_BASE_*`, `PQC_LBW_WDATA_*`, `PQC_CFG`, `PQC_SECURE_PUSH_IND`, and `PQC_STS_*`.
- Arbitration is a major sub-block: `ARB_MASK`, `ARB_CFG_*`, `ARB_WRR_WEIGHT_*`, `ARB_MST_AVAIL_CRED_*`, `ARB_MST_CHOICE_PUSH_OFST_*`, `ARB_ERR_*`, `ARB_STATE_STS`, and related registers.
- Tail registers cover ARC CQ state, address overrides, engine/QM base windows, L2H compare/mask registers, local-range setup, rate limiters, indirect APB gateway access, and performance counters.

## Control flow
- The file itself has no executable flow, but its register ordering reveals the intended programming flow.
- Bring-up likely starts with global queue-manager enable/error policy registers, then programs PQ/CQ/CP ring locations and sizes, then configures PQC and arbiter behavior.
- Runtime submission flow is implied by producer/consumer index registers: software advances PQ producer indices, hardware advances CQ/CP state, and status registers expose progress.
- Error-handling flow is implied by dedicated capture registers near the end of the map such as `GLBL_ERR_ADDR_*` and `GLBL_ERR_WDATA`.
- Service/debug flow is implied by indirect APB gateway registers and performance counters, which give software a path to inspect or configure related sub-logic.

## Dependencies
- This file is paired with `pdma0_qm_masks.h`; addresses here need the bitfield macros there to be used safely.
- It assumes MMIO helper code elsewhere in the driver stack that can read and write 32-bit hardware registers.
- The repeated families imply dependency on higher-level queue abstractions in the driver: queue descriptors, ring management, command submission, interrupt/error handlers, and possibly ARC firmware coordination.

## Integration points
- Any Gaudi2 driver code that programs the `PDMA0` queue manager integrates through these macros.
- The file bridges several logical subsystems in one address space: host queue submission, command-processor execution, ARC coordination, arbitration, error reporting, and performance measurement.
- The presence of local-range, engine-base, and L2H registers shows integration with address translation or address-windowing logic external to the queue manager proper.
- The `SEI_*` and error-related registers make this file part of interrupt and fault-management flows, not just steady-state queue configuration.

## Risks
- The address map is large and repetitive, especially across indexed queue and credit registers, which makes off-by-one indexing mistakes likely.
- Some register families differ only by suffixes such as `PTR`, `TSIZE`, `CTL`, `STS`, `IFIFO`, or `*_HI`/`*_LO`; selecting the wrong one could produce subtle corruption rather than an obvious fault.
- Because this is auto-generated, any mismatch with the corresponding mask file or RTL would silently misprogram hardware.
- The block mixes control, status, debug, and error capture in one namespace, so careless code can write read-only/status-style registers or read stale latched fault data.

## Test/build signals
- The header is compile-friendly: include guard, no code generation at compile time, and straightforward macro definitions.
- Address monotonicity and strong naming regularity are useful review signals; many register families appear in clean contiguous ranges.
- There are no unit tests in the file. Functional validation would require successful PDMA queue initialization, ring traffic, CQ completion behavior, CP fence handling, arbiter stability, and correct error capture during fault injection.
- The auto-generated banner is an important maintenance signal: correctness is expected to come from the generator and hardware spec, not from manual edits.
