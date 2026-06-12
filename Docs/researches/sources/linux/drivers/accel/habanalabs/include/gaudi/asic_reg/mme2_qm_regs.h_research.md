# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/mme2_qm_regs.h

## Purpose
This header is an auto-generated register map for the Gaudi `MME2_QM` queue-manager (`QMAN`) block. It defines the MMIO interface used to submit work to MME2, manage producer/completion queues, configure command processing, observe arbitration state, and surface queue-related faults.

## Important APIs/Data Structures
The file provides symbolic register-address macros only.

Major register groups:
- `mmMME2_QM_GLBL_*`: top-level enable, stop/flush, protection, error configuration, secure/non-secure properties, status, and message-enable controls.
- `mmMME2_QM_PQ_*`: producer-queue base addresses, sizes, producer/consumer indices, configuration, AXI user fields, and status for queues `0..3`.
- `mmMME2_QM_CQ_*`: completion-queue configuration and runtime state for queues `0..4`, including queue pointers, sizes, control fields, pointer/status mirrors, and IFIFO counters.
- `mmMME2_QM_CP_*`: command-processor message bases, LDMA offsets, fence data/counters, current instruction capture, barrier configuration, debug windows, and AXI user fields.
- `mmMME2_QM_ARB_*`: arbitration configuration, chooser state, weighting/credit status, and master/slave observation registers.
- `mmMME2_QM_CGM_*`: congestion or credit-management registers.
- `mmMME2_QM_LOCAL_RANGE_*`, `CSMR_STRICT_PRIO_CFG`, `HBW_RD_RATE_LIM_CFG_*`, `LBW_WR_RATE_LIM_CFG_*`, `GLBL_AXCACHE`, `IND_GW_APB_*`, `GLBL_ERR_ADDR_*`, `GLBL_ERR_WDATA`, `GLBL_MEM_INIT_BUSY`: address-range, traffic shaping, indirect gateway, and fault-capture support.

The implicit data structures are queue slots repeated by index:
- four producer queues (`PQ_*_0..3`)
- five completion queues (`CQ_*_0..4`)
- five command-processor lanes/contexts mirrored across many `CP_*_0..4` and `ARB_*_0..4` registers

## Control Flow
The hardware-facing control flow implied by the register layout is:
1. Software enables and configures the global queue-manager state through `GLBL_CFG*`, security properties, and protection registers.
2. Producer queues are provisioned with base addresses, sizes, and credit/inflight limits via `PQ_*`.
3. Completion queues are provisioned similarly with `CQ_CFG*`, pointer registers, sizes, and control fields.
4. The command processor is wired to message buffers, DMA offsets, fences, and barrier behavior via `CP_MSG_*`, `CP_LDMA_*`, `CP_FENCE*`, and `CP_BARRIER_CFG_*`.
5. Arbitration and bandwidth behavior are tuned through `ARB_*`, `HBW_*`, `LBW_*`, `CGM_*`, and strict-priority controls.
6. Software submits work by advancing PQ indices, then monitors CQ state, CP status, fence counters, or interrupt/message status to determine progress or failure.
7. On faults, `GLBL_STS1_*`, `GLBL_ERR_ADDR_*`, `GLBL_ERR_WDATA`, indirect-APB status, and arbitration diagnostics provide capture points.

The register families show a classic queue-manager pipeline: submit through producer queues, execute through a command processor, complete via completion queues, arbitrate shared resources, then surface faults/status through global diagnostics.

## Dependencies
The header is self-contained and declarative. It depends on external driver code to perform:
- MMIO reads/writes
- queue descriptor formatting
- interrupt or polling loops
- error handling and recovery

Within the listed source set, it pairs naturally with `mme2_ctrl_regs.h`, whose descriptor/control programming is the payload that this queue manager schedules.

## Integration Points
- MME execution path: this queue manager is the software submission front end for the MME2 control block.
- Security/translation domain setup: `GLBL_SECURE_PROPS_*` and `GLBL_NON_SECURE_PROPS_*` carry ASID/MMBP-style tagging, tying queue traffic to address-space or policy machinery.
- Synchronization: command-processor fences, barriers, and message bases connect the queue manager to synchronization and notification paths.
- Memory/interconnect tuning: `HBW_RD_RATE_LIM_CFG_*`, `LBW_WR_RATE_LIM_CFG_*`, `GLBL_AXCACHE`, and arbitration/credit registers integrate the block with wider fabric QoS policy.
- Debug and servicing: `IND_GW_APB_*` suggests indirect access into subordinate APB-visible logic from the QM control surface.

## Risks
- Indexing mismatch: PQ is 4-wide while CQ and many CP/ARB groups are 5-wide, so shared loops in driver code can easily target the wrong width.
- Multi-stage configuration: queue base, size, PI/CI, and control registers must agree; partial initialization would leave the scheduler in an inconsistent state.
- Security-property mistakes: secure/non-secure properties are repeated across lanes and likely need exact ASID/MMBP programming.
- Fault-handling complexity: errors can originate in PQ/CQ/CP/arbitration/indirect gateway paths, so simplistic recovery logic may miss the true source.
- Generator regularity risk: many fields are repetitive; handwritten code that assumes fixed stride patterns without symbolic macros would be fragile.

## Test/Build Signals
- Build signal: inclusion into driver code validates macro names only; there is no executable logic in this file.
- Structural signal: the address map is tightly clustered and grouped by subsystem, which supports generator correctness.
- Review signal: repeated lane/group patterns enable mechanical validation of queue counts and per-lane stride consistency.
- Runtime signal: the presence of detailed status and capture registers (`GLBL_STS*`, `CQ_*_STS`, `CP_STS_*`, `ARB_*_STS`, `GLBL_ERR_*`) indicates integration testing should rely on MMIO-state inspection during queue submission and teardown.
