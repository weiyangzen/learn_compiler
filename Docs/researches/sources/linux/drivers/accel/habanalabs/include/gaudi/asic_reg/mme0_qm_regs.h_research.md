# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/mme0_qm_regs.h

## Purpose
This auto-generated header defines the raw MMIO register offsets for the Gaudi `MME0_QM` queue-manager block. It describes the address map for global queue-manager control, producer queues, completion queues, command-processor state, arbitration logic, clock-gating/rate-limiting controls, indirect APB gateway access, and fault-capture registers.

## Important APIs/data structures
The file contains only `#define` register offsets. Its logical layout is:

- Global QM registers:
  - `mmMME0_QM_GLBL_CFG*`
  - `mmMME0_QM_GLBL_PROT`
  - `mmMME0_QM_GLBL_ERR_CFG`
  - secure/non-secure property registers
  - `mmMME0_QM_GLBL_STS*`
  - `mmMME0_QM_GLBL_MSG_EN_*`
- Producer queue bank for four PQs:
  - base low/high
  - size
  - producer/consumer indices
  - queue config
  - ARUSER attributes
  - queue status
- Completion queue bank for five CQs:
  - config/status
  - ring pointer low/high
  - transfer size
  - control
  - live status mirrors and IFIFO counts
- Command processor bank for five contexts:
  - message base addresses for four message slots
  - LDMA size/source/destination offsets
  - fence read data and counters
  - CP status, current instruction pointer, barrier config, debug state
  - ARUSER/AWUSER attributes
- Arbitration block:
  - `mmMME0_QM_ARB_CFG_*`
  - weighted-round-robin weights
  - 32 master credit registers
  - choice-push offsets
  - master/slave enable and quiet/watchdog controls
  - message-awuser and message-base registers
  - state/error/fullness status
- Clock-gating/local-range/rate-limiter block:
  - `mmMME0_QM_CGM_*`
  - `mmMME0_QM_LOCAL_RANGE_*`
  - `mmMME0_QM_CSMR_STRICT_PRIO_CFG`
  - HBW/LBW rate-limiter registers
  - `mmMME0_QM_GLBL_AXCACHE`
- Indirect APB gateway and error capture:
  - `mmMME0_QM_IND_GW_APB_*`
  - `mmMME0_QM_GLBL_ERR_ADDR_*`
  - `mmMME0_QM_GLBL_ERR_WDATA`
  - `mmMME0_QM_GLBL_MEM_INIT_BUSY`

The effective data structures are indexed register families: 4 PQ contexts, 5 CQ contexts, 5 CP contexts, and 32 arbitration master-credit entries.

## Control flow
The register ordering reflects the intended queue-manager execution flow:

1. Global QM enable/protection/error policy is configured first.
2. Producer queues are provisioned with base addresses, sizes, and indices so producers can submit work descriptors.
3. Completion queues are configured to report completions and status back to software.
4. The command processor is configured with message bases, LDMA offsets, fence counters, and barriers so it can execute queue commands and synchronization operations.
5. The arbitration block schedules traffic among masters using credits, weights, and choice queues.
6. Clock gating and rate limiting shape behavior once the steady-state pipeline is active.
7. Indirect APB access and fault registers support maintenance, diagnostics, and error investigation.

Although there is no code here, the register map makes the queue-manager pipeline visible: PQ ingestion, CQ reporting, CP execution, arbitration, then supporting debug and maintenance facilities.

## Dependencies
Primary dependencies are:

- `mme0_qm_masks.h` for bitfield definitions required to encode and decode most registers safely.
- Driver MMIO helpers that perform 32-bit register reads/writes against these offsets.
- MME control logic, because the QM block is the submission and scheduling side that feeds `MME0_CTRL`.

The address layout also depends on the Gaudi ASIC memory map. Consumers must already know the MMIO base for the `MME0_QM` hardware block.

## Integration points
Key integration points in the driver are likely:

- Queue creation/setup code that initializes PQ and CQ rings.
- Command submission code that advances PQ producer indices and interprets CQ completion state.
- Command-processor setup and debug code that manages message areas, fences, and barrier configuration.
- Scheduler/arbitration tuning code that sets weights, credits, and quiet periods.
- Security or virtualization support that programs ARUSER/AWUSER behavior and secure properties through associated masks.
- Error recovery code that reads global fault-capture and arbitration error status after submission failures.

This header also pairs directly with:

- `mme0_qm_masks.h` for field semantics.
- `mme0_ctrl_regs.h` for the MME engine block ultimately driven by queued work.
- `gaudi_regs.h`, which re-exports this map into the wider Gaudi register namespace.

## Risks
- The file is large and highly repetitive. Wrong index selection between PQ/CQ/CP contexts is an obvious maintenance hazard.
- Completion queues have five instances while producer queues have four; assuming symmetry would create indexing bugs.
- Command-processor state mixes transport details, fences, barriers, and AXI attributes in one flat map, so incorrect sequencing in client code can be difficult to debug.
- Arbitration exposes many low-level knobs such as master credits and choice offsets. Misprogramming can degrade fairness or deadlock progress without any compile-time signal.
- The raw offsets provide no type or width information, so callers must know whether a field is configuration, status, pointer, or counter and how it should be updated.

## Test/build signals
- The file is auto-generated and include-guarded, which suggests consistency with a hardware source database.
- The address map is internally structured and monotonic by sub-block, a positive sign that the generator preserved logical grouping.
- Full utility depends on `mme0_qm_masks.h`; the absence of inline field descriptions means test confidence must come from functional queue-manager bring-up and runtime diagnostics.
- Presence of explicit status, debug, error, and memory-init-busy registers indicates the hardware interface was designed to support low-level validation and failure triage.
