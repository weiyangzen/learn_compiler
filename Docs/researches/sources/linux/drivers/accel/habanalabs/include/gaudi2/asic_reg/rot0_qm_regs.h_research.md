# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/rot0_qm_regs.h

## Purpose
This auto-generated header defines the main MMIO register map for the rotator queue manager (`ROT0_QM`). It covers global configuration, producer/consumer queues, completion queues, command-processor state, arbitration, ARC-facing completion handling, error/status reporting, indirect APB gateway access, and performance counters.

## Important APIs/data structures
The file has no code objects beyond macros, but the register bank is structured enough to read as a hardware API:
- Global/QMAN-level control: `GLBL_CFG*`, `GLBL_ERR_*`, `GLBL_AXCACHE`, `GLBL_STS*`, `GLBL_PROT`.
- Producer queues: `PQ_BASE_{LO,HI}_0..3`, `PQ_SIZE_*`, `PQ_PI_*`, `PQ_CI_*`, `PQ_CFG*_*`, `PQ_STS*_*`.
- Completion queues: `CQ_CFG*_*`, `CQ_STS*_*`, `CQ_PTR_{LO,HI}_*`, `CQ_TSIZE_*`, `CQ_CTL_*`, status mirrors, IFIFO state, and CI shadowing.
- Command processor: `CP_MSG_BASE*`, `CP_FENCE*`, `CP_BARRIER_CFG`, `CP_LDMA_*`, `CP_STS_*`, current instruction, predicates, debug, CPDMA credits, input data, `CP_CFG`, switch/watchdog registers.
- PQ cache / push-queue cache: `PQC_HBW_*`, `PQC_LBW_*`, `PQC_CFG`, `PQC_SECURE_PUSH_IND`, `PQC_STS_*`.
- Arbitration fabric: `ARB_MASK`, `ARB_CFG_*`, `ARB_CHOICE_Q_PUSH`, large families of `ARB_MST_*`, `ARB_SLV_*`, WRR weights, error status, credits, and quiet period controls.
- ARC integration: `ARC_CQ_*`, ARC/local-bus base addresses, ARC/QMAN base-address programming, ARC secure push indication.
- Diagnostics/peripheral access: `SEI_STATUS`, `SEI_MASK`, `GLBL_ERR_ADDR_*`, `GLBL_ERR_WDATA`, `L2H_*`, local range registers, rate-limiter config, indirect APB gateway, performance counters.

The replicated counts align with `gaudi2.h`: 4 producer queues, 5 completion queues, and 5 command-processor contexts per QMAN are all visible in the naming.

## Control flow
The header contains no executable logic, but the register organization implies a standard queue-manager lifecycle:
1. Program global config and error policy.
2. Initialize PQ and CQ base addresses, sizes, and pointers.
3. Configure CP message/fence infrastructure and any DMA-related offsets.
4. Enable or tune arbitration, credits, and push-cache behavior.
5. Monitor status, errors, IFIFO/CI mirrors, and performance counters during runtime.

The ARC-specific CQ registers indicate that an embedded ARC control path participates in completion handling alongside host-managed queues.

## Dependencies
- Depends on `gaudi2.h` for system-level counts that explain the register replication.
- Integrates with `rot0_qm_arc_aux_regs.h` for ARC firmware/control-plane operation.
- Integrates with `rot0_qm_axuser_nonsecured_regs.h` and `rot0_qm_cgm_regs.h` for transaction metadata and clock/CGM tuning.
- Ultimately supports the rotator engine described in `rot0_regs.h` and `rot0_desc_regs.h`.

## Integration points
- Scheduler or submission code can use PQ/CQ/CP registers to enqueue rotator work and receive completions.
- Firmware-assisted queue management can coordinate through ARC CQ mirrors and ARC base-address programming.
- Error handling can decode failed addresses and data through `GLBL_ERR_ADDR_*` and `GLBL_ERR_WDATA`.
- Performance/debug tooling can sample arbitration credits, IFIFO heads, and free/idle counters for throughput analysis.

## Risks
- The register space is broad and heavily replicated; index mix-ups between PQ, CQ, CP, ARC CQ, and PQC banks are a realistic maintenance risk.
- Queue pointers and sizes are split across multiple registers; inconsistent initialization could corrupt work queues without immediate compile-time detection.
- Arbitration programming is extensive, with many `ARB_MST_*` registers; over-tuning can lead to starvation or deadlock-like symptoms.
- The indirect APB gateway is powerful but opaque from this header alone, which raises the chance of hidden side effects in debug code.

## Test/build signals
- Build signal: header-only macro map with regular replication that matches Gaudi2 queue-manager topology.
- Runtime signal: healthy integration should show advancing producer/consumer indices, stable completion queues, and meaningful performance counters without `GLBL_ERR_*` assertions.
