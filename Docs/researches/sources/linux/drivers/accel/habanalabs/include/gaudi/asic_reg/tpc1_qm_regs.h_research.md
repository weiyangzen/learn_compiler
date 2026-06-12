# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc1_qm_regs.h

## Purpose
This auto-generated header maps the Gaudi `TPC1_QM` queue-manager register block. It exposes offsets for the command submission path that feeds TPC1, including producer/completion queues, command processor state, arbitration, error capture, and rate control. The register span in this file runs from `0xE48000` through `0xE48D00`.

## Important APIs/Data Structures
The file exports `#define` constants prefixed with `mmTPC1_QM_`.

- `GLBL_*`: global queue-manager configuration, protection, secure/non-secure properties, status, message enables, AX cache policy, and captured error information.
- `PQ_*_<0..3>`: four producer queues, each with base address, size, producer index, consumer index, configuration, AXI user bits, and status.
- `CQ_*_<0..4>` plus `CQ_PTR_*`, `CQ_TSIZE_*`, `CQ_CTL_*`, `CQ_*_STS`, `CQ_IFIFO_CNT_*`: five completion queues with configuration, pointers, transfer size, control, status mirrors, and FIFO occupancy.
- `CP_MSG_BASE{0,1,2,3}_ADDR_*_<0..4>`: command-processor message ring or mailbox base addresses for five channels.
- `CP_LDMA_*_<0..4>`: local DMA transfer size and source/destination offset programming.
- `CP_FENCE{0,1,2,3}_{RDATA,CNT}_<0..4>`, `CP_STS_<0..4>`, `CP_CURRENT_INST_*_<0..4>`, `CP_BARRIER_CFG_<0..4>`, `CP_DBG_0_<0..4>`: command-processor execution/fence/barrier/diagnostic state across five contexts.
- `CP_ARUSER_31_11_<0..4>`, `CP_AWUSER_31_11_<0..4>`: AXI attributes for command-processor traffic.
- `ARB_*`: arbitration policy, weighted round-robin weights, per-master credit accounting, queue fullness, slave selection, error cause reporting, and message steering.
- `CGM_*`, `LOCAL_RANGE_*`, `CSMR_STRICT_PRIO_CFG`, rate-limit registers, and `IND_GW_APB_*`: congestion management, address-range control, strict-priority behavior, and indirect gateway access.

## Control Flow
There is no C control flow in the header, but the register families imply a hardware scheduling pipeline:

1. Software sets global security/protection policy and configures producer/completion queue memory.
2. Producers advance `PQ_PI_*` while hardware consumes work via `PQ_CI_*`.
3. Completion queues capture finished work and expose pointer/control state through `CQ_*` and `CQ_*_STS`.
4. The command processor uses message bases, LDMA offsets, fence counters, and barrier configuration to emit and synchronize internal commands.
5. The arbiter assigns shared resources using credits, WRR weights, and slave-choice logic while status/error registers expose congestion or protocol faults.
6. Gateway and error registers support indirect access and post-failure diagnosis.

## Dependencies
This header has no C-level dependencies beyond inclusion by queue-management code. Its operational dependencies are MMIO helpers and higher-level driver logic that owns queue memory, interrupt handling, and TPC dispatch sequencing. Like the CFG header, it is clearly generated from an external hardware description.

## Integration Points
- Queue submission code integrates through `PQ_*` and `CQ_*` registers.
- Firmware-like command sequencing or driver micro-scheduler logic integrates through the `CP_*` families.
- Shared interconnect/resource scheduling integrates through `ARB_*` and `CGM_*`.
- Security partitioning and transaction attribution integrate through `GLBL_SECURE_PROPS_*`, `GLBL_NON_SECURE_PROPS_*`, `CP_*USER*`, and `GLBL_PROT`.
- Fault handling integrates through `GLBL_ERR_*`, arbiter error registers, and queue status mirrors.

## Risks
- Queue-manager programming spans many related registers per queue/context, so incomplete initialization can leave hardware in a partially armed state.
- Producer/completion ring mis-sizing or pointer mismanagement would likely surface only at runtime.
- Credit-based arbitration is sensitive to mismatched policy registers; starvation or deadlock is a realistic integration risk.
- Secure and non-secure property registers indicate isolation concerns, so incorrect configuration could become a functional or security bug.
- Because the file contains only offsets, field semantics are opaque here; consumers must already know bit layouts from other sources.

## Test/Build Signals
- Strong build signal: the file is straightforward preprocessor content with a valid include guard.
- Strong structural signal: PQ, CQ, CP, and ARB blocks are regular and densely patterned, consistent with generated hardware interface code.
- Weak validation signal: this header alone contains no behavioral tests, no reset values, and no field definitions.
- Practical runtime validation would require queue bring-up tests that advance PQ/CQ pointers, observe CP fence/barrier state, and confirm arbiter/error registers stay healthy under load.
