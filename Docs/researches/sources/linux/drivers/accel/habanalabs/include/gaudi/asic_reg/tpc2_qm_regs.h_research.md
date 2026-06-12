# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc2_qm_regs.h

## Purpose
This auto-generated header defines the queue-manager MMIO map for `TPC2_QM`. It provides the symbolic register offsets needed to submit work to TPC2, track completions, coordinate command-processor execution, arbitrate shared resources, and inspect queue-manager faults. The register span in this file runs from `0xE88000` through `0xE88D00`.

## Important APIs/Data Structures
The file exports only `mmTPC2_QM_*` register-offset macros.

- `GLBL_*`: top-level configuration, protection, security attributes, message enables, status, AX cache policy, and error capture registers.
- `PQ_*_<0..3>`: four producer-queue descriptors containing ring base address, size, head/tail style indices, config words, AXI-user bits, and status.
- `CQ_*_<0..4>`, `CQ_PTR_*_<0..4>`, `CQ_TSIZE_*_<0..4>`, `CQ_CTL_*_<0..4>`, `CQ_*_STS_<0..4>`, `CQ_IFIFO_CNT_<0..4>`: five completion queues and their shadow status/state.
- `CP_MSG_BASE{0..3}_ADDR_*_<0..4>`, `CP_LDMA_*_<0..4>`, `CP_FENCE*_<0..4>`, `CP_STS_<0..4>`, `CP_CURRENT_INST_*_<0..4>`, `CP_BARRIER_CFG_<0..4>`, `CP_DBG_0_<0..4>`, `CP_*USER*_<0..4>`: command-processor channels, DMA offsets, synchronization state, diagnostics, and transaction attributes.
- `ARB_*`: weighted scheduling policy, per-master credit accounting, choice queue offsets, slave selection, message properties, status, and error reporting.
- `CGM_*`, `LOCAL_RANGE_*`, `CSMR_STRICT_PRIO_CFG`, rate-limit registers, `IND_GW_APB_*`: congestion management, locality/range configuration, access throttling, and indirect gateway access.

## Control Flow
There is no software control flow here, but the register organization implies the following lifecycle:

1. Configure global policy and initialize PQ/CQ rings in memory.
2. Feed work into producer queues by updating queue bases, sizes, and producer indices.
3. Let hardware retire work and publish results into completion queues whose pointers and transfer sizes are readable through control and status mirrors.
4. Use the command-processor register sets to emit messages, perform local DMA, enforce fences/barriers, and inspect current instruction state.
5. Let the arbiter enforce fairness and traffic shaping across masters while CGM/rate-limit blocks constrain bandwidth behavior.
6. Inspect global and arbiter error registers when queue progress or transaction correctness degrades.

## Dependencies
The header has no code-level dependencies besides inclusion by MMIO-capable driver code. Operationally it depends on queue-allocation code, interrupt handling, and TPC2 dispatch logic that knows the bit-level semantics of the exposed registers. The generated-file notice suggests the layout originates in a hardware database outside this file.

## Integration Points
- Submission paths integrate through `PQ_*`.
- Completion polling or interrupt-driven retirement integrates through `CQ_*` and `CQ_*_STS`.
- Micro-scheduling, fence orchestration, and internal DMA flows integrate through `CP_*`.
- Shared-fabric fairness and diagnostic logic integrate through `ARB_*` and `CGM_*`.
- Security and address-policy logic integrate through `GLBL_PROT`, secure/non-secure property registers, and AXI-user fields.

## Risks
- TPC queue-manager state is spread across many coordinated registers, so initialization order errors are plausible.
- Copying settings from another TPC instance without fixing the instance-local macro set would target the wrong hardware block.
- Queue pointer/index bugs or inconsistent ring sizes can compile cleanly but fail catastrophically at runtime.
- Arbitration and rate-limit misconfiguration can cause starvation or misleading performance regressions that are hard to attribute.
- The header exposes offsets only; missing field definitions in this file mean misuse is not self-documenting.

## Test/Build Signals
- Strong build signal: the header is syntactically simple and guarded.
- Strong structural signal: repeated PQ/CQ/CP/ARB families suggest generator-driven consistency rather than ad hoc edits.
- Weak functional signal: there are no assertions, inline descriptions, or test vectors here.
- Best validation would be driver-level tests that submit work through TPC2 queues, observe completion movement, and verify that error and arbiter status registers remain clean under stress.
