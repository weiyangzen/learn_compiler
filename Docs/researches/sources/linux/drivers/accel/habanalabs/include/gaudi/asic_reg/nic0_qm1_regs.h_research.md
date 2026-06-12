# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/nic0_qm1_regs.h

## Purpose
This header is an auto-generated MMIO register map for the `NIC0_QM1` queue-manager block. It defines the second queue-manager instance for NIC0, using the same queue-manager architecture and register family layout as `NIC0_QM0` but at a distinct base address range.

## Important APIs/Data Structures
The file provides register-address macros only.

The register layout is organized into the same major groups as `NIC0_QM0`:
- `mmNIC0_QM1_GLBL_*`: block-wide configuration, security policy, protection, status, and message enables.
- `mmNIC0_QM1_PQ_*`: four producer queues with base addresses, sizes, queue indices, config, AXI user fields, and status.
- `mmNIC0_QM1_CQ_*`: five completion queues with config, pointer/state mirrors, controls, sizes, and IFIFO counters.
- `mmNIC0_QM1_CP_*`: command-processor resources, including message base addresses, LDMA offsets, fence state, current-instruction capture, barriers, debug windows, and AXI user settings across contexts `0..4`.
- `mmNIC0_QM1_ARB_*`: arbiter configuration and status machinery.
- Supporting controls: `CGM_*`, `LOCAL_RANGE_*`, `CSMR_STRICT_PRIO_CFG`, `HBW_RD_RATE_LIM_CFG_*`, `LBW_WR_RATE_LIM_CFG_*`, `GLBL_AXCACHE`, `IND_GW_APB_*`, `GLBL_ERR_*`, and `GLBL_MEM_INIT_BUSY`.

The most important structural takeaway is instance symmetry: the queue-manager schema is stable across QM0 and QM1, which strongly suggests the driver should abstract instance ID and base selection rather than duplicate logic.

## Control Flow
The implied control flow matches the other QMAN headers:
1. Bring the block up through global configuration and access/security policy.
2. Configure producer queues and completion queues with backing-ring addresses, sizes, and flow-control limits.
3. Configure command-processor messaging, DMA offsets, fence tracking, and barriers.
4. Adjust arbitration and bandwidth/priority knobs for the workload profile.
5. Submit work through PQ updates and observe forward progress through CQ, CP, and arbitration status.
6. On failure or bring-up issues, inspect error capture, indirect-gateway status, and memory-init-busy state.

The only instance-specific difference visible here is addressing; the execution model is shared with `NIC0_QM0`.

## Dependencies
The header is standalone and declarative. It relies on external code to do MMIO and implement queue semantics.

Within the listed source set, its main dependencies and comparisons are:
- `nic0_qm0_regs.h`: same schema, different instance/base offsets
- `nic0_qm0_masks.h`: although not named for QM1, it reveals the field semantics used by the same queue-manager architecture
- `mme2_qm_regs.h`: another sibling queue-manager block using the same overall design

## Integration Points
- NIC multi-queue scaling: the existence of QM0 and QM1 implies NIC0 can expose multiple queue-manager instances, likely for parallel submission domains or traffic classes.
- Shared driver abstractions: common `GLBL/PQ/CQ/CP/ARB` families mean one software path can likely service both QM0 and QM1 with instance-specific register bases.
- Security and translation tagging: secure/non-secure property registers indicate integration with system-wide address-space and protection policy.
- Diagnostics and recovery: error-address/data capture, indirect gateway access, and status mirrors provide the software hooks for debugging this instance independently of QM0.

## Risks
- Wrong-instance programming: the names differ only by `QM0` vs `QM1`, so copy/paste bugs can redirect writes to the wrong NIC queue-manager instance.
- Assumed mask reuse: field semantics likely match QM0, but the exact QM1 mask header is not part of this work item; software must ensure instance-specific mask usage stays aligned with the register map.
- Synchronization complexity: when both QM0 and QM1 are active, queue/fence/debug state must be tracked per instance to avoid cross-instance misinterpretation.
- Partial initialization risks are the same as for all QMAN blocks because queue state spans multiple related registers.

## Test/Build Signals
- Build signal: compilation confirms the macro namespace exists and remains stable.
- Symmetry signal: close correspondence with `nic0_qm0_regs.h` is a strong generator-consistency check and a cue for shared test coverage.
- Runtime signal: bring-up and regression tests should exercise instance isolation by configuring QM1 independently, verifying queue progress, and checking that error/status registers report only QM1-local activity.
