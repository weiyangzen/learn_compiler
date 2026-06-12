# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc3_qm_regs.h

## Purpose
This auto-generated header provides the register-offset map for the `TPC3_QM` queue manager in Gaudi hardware. Its role is to let driver code configure and inspect TPC3 submission queues, completion queues, command-processor state, arbitration logic, congestion/rate control, and error capture without embedding raw addresses. The register span in this file runs from `0xEC8000` through `0xEC8D00`.

## Important APIs/Data Structures
The file exposes a single macro namespace: `mmTPC3_QM_*`.

- `GLBL_*`: queue-manager-wide configuration, security/protection properties, status, messaging control, AX cache policy, and captured error address/data.
- `PQ_*_<0..3>`: four producer-queue records with base, size, producer index, consumer index, config, ARUSER attributes, and status.
- `CQ_*_<0..4>`, pointer/size/control registers, mirrored status registers, and `CQ_IFIFO_CNT_<0..4>`: five completion-queue contexts plus visibility into their active hardware state.
- `CP_MSG_BASE{0..3}_ADDR_*_<0..4>`, `CP_LDMA_*_<0..4>`, `CP_FENCE*_<0..4>`, `CP_STS_<0..4>`, `CP_CURRENT_INST_*_<0..4>`, `CP_BARRIER_CFG_<0..4>`, `CP_DBG_0_<0..4>`, `CP_*USER*_<0..4>`: command-processor channels, DMA offsets, synchronization machinery, execution snapshots, and diagnostics.
- `ARB_*`: weighted arbitration policy, available-credit tables for 32 masters, credit increment logic, choice queue offsets, slave/master relationship controls, message properties, and error/status registers.
- `CGM_*`, `LOCAL_RANGE_*`, `CSMR_STRICT_PRIO_CFG`, `HBW_RD_RATE_LIM_CFG_*`, `LBW_WR_RATE_LIM_CFG_*`, and `IND_GW_APB_*`: congestion management, address range limits, bandwidth throttling, and indirect APB gateway access.

## Control Flow
No software control flow exists in the header, but the hardware-facing lifecycle is evident:

1. Configure global policy and provision PQ/CQ backing memory.
2. Submit work by updating producer-queue state while hardware advances consumer state.
3. Observe completion traffic through CQ control/state mirrors and FIFO counters.
4. Use command-processor registers to manage internal messages, DMA offsets, fences, barriers, and instruction sequencing.
5. Let arbiter and congestion-management blocks shape shared-resource usage and expose pressure/fault state.
6. Diagnose failures through global error capture, arbiter errors, and indirect gateway status.

## Dependencies
This header is self-contained as C source but operationally depends on MMIO-capable driver code, queue-allocation logic, and external knowledge of the bitfield encodings. The generated-file banner indicates the authoritative source is a hardware register database, not hand-authored software logic.

## Integration Points
- Queue-submission code integrates through `PQ_*`.
- Completion handling integrates through `CQ_*`, `CQ_*_STS`, and FIFO counters.
- Internal command sequencing and synchronization integrate through the `CP_*` families.
- Shared-fabric scheduling and performance controls integrate through `ARB_*`, `CGM_*`, and rate-limit registers.
- Isolation and error reporting integrate through secure/non-secure global properties, protection settings, and captured error registers.

## Risks
- Highly regular multi-context register families make off-by-one context selection bugs plausible.
- Queue setup, command-processor setup, and arbitration policy must agree; mismatches can lead to runtime stalls without compile-time signals.
- Instance confusion is a real risk because this file mirrors TPC1/TPC2 queue-manager structure almost exactly while targeting a different base address range.
- Security/property registers suggest that incorrect setup could violate isolation or route transactions with the wrong attributes.
- The absence of field-level documentation in the file itself makes correct usage dependent on external specifications.

## Test/Build Signals
- Strong build signal: correct include guard and straightforward macro-only content.
- Strong structural signal: repeated queue, command-processor, and arbiter patterns are consistent with machine-generated hardware interface headers.
- Weak direct test signal: no tests, field descriptions, or invariants are embedded here.
- Effective validation would require driver tests that exercise TPC3 queue submission, completion progress, CP fence/barrier behavior, and error-free arbiter operation under contention.
