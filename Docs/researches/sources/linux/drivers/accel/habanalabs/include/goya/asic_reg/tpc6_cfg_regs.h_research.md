# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/tpc6_cfg_regs.h

## Purpose
- Auto-generated configuration register map for the `TPC6_CFG` compute engine.
- Defines the software-visible state needed to describe tensors, kernel binaries, scalar/thread context, execution control, interrupts, and MBIST for TPC6.

## Important APIs/Data Structures
- Exports 432 `#define mmTPC6_CFG_*` constants.
- Eight `KERNEL_TENSOR_*` banks each contain base address, padding, tensor config, and five-dimensional size/stride/base-offset registers.
- Kernel launch state includes kernel base address, TID base/size for five dimensions, `KERNEL_SRF_0..31`, kernel config, and sync-object messaging.
- Core control/status includes flags, semaphore, status, command/execute/stall, I-cache base, MSS config, interrupt cause/mask, and TSB config registers.
- A mirrored `QM_*` bank repeats tensor, TID, SRF, kernel config, and sync-object structures for queue-managed launches.
- `ARUSER`, `AWUSER`, and `FUNC_MBIST_*` provide bus-attribute and memory-test interfaces.

## Control Flow
- This file contains no executable code.
- The register families imply a launch sequence of descriptor preparation, kernel/context binding, execution trigger, then completion/fault observation through status and interrupts.
- The duplicated `QM_*` state indicates that queued execution can stage the same logical payload as direct programming.

## Dependencies
- Compile-time dependency is just the preprocessor.
- Runtime users need MMIO helpers, field encodings, kernel image placement, and submission code external to this header.
- `goya.h` provides device-wide constants that contextualize this block within an eight-TPC device layout.

## Integration Points
- Integrates with TPC6 dispatch and with the paired `tpc6_qm_regs.h` and `tpc6_cmdq_regs.h` queueing blocks.
- Async-event IDs in `goya_async_events.h` for TPC6 ECC, decode, queue manager, command queue, performance monitor, and kernel errors align with the state surfaces exposed here.
- This config map is the hardware landing zone for compiler/runtime-produced tensor and kernel metadata.

## Risks
- Large repeated register banks make slot-selection and dimension-ordering mistakes likely.
- Separate direct and queue-managed launch banks raise stale-state and wrong-path programming risks.
- Execution, stall, and interrupt controls are synchronization-critical and prone to ordering bugs.
- MBIST controls should remain fenced off from normal runtime programming.

## Test/Build Signals
- Build-time checks are limited to symbol availability.
- Effective validation requires on-device kernel launch tests covering direct and queue-mediated execution paths plus interrupt/status handling.
- Most regressions would emerge as runtime launch failures or wrong MMIO accesses rather than as failures inside this header itself.
