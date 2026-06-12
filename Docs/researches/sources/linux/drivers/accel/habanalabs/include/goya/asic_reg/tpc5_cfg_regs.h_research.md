# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/tpc5_cfg_regs.h

## Purpose
- Auto-generated register map for the `TPC5_CFG` compute-core configuration block.
- Provides the TPC5 programming interface for tensor descriptors, kernel launch state, execution controls, status, interrupts, and built-in memory-test hooks.

## Important APIs/Data Structures
- Exports 432 `#define mmTPC5_CFG_*` address macros.
- Kernel-side tensor state exists for eight tensor slots with per-slot base address, padding, config, and five-dimensional size/stride/base-offset triplets.
- Execution payload state includes kernel base address, per-dimension TID base/size, `KERNEL_SRF_0..31`, kernel config, and sync-object message registers.
- Direct core control uses `STATUS`, `TPC_CMD`, `TPC_EXECUTE`, `TPC_STALL`, interrupt cause/mask, semaphore/flag registers, I-cache and SM base pointers, and other engine configuration knobs.
- A mirrored `QM_*` programming bank duplicates tensor, TID, SRF, kernel-config, and sync-message structures for queue-managed dispatch.
- `ARUSER`, `AWUSER`, and `FUNC_MBIST_*` registers expose bus-tagging and manufacturing-test controls.

## Control Flow
- The file is static data, but the register naming clearly describes launch orchestration.
- Software populates tensor descriptors and scalar/thread geometry, binds a kernel image, then triggers execution and watches `STATUS` and interrupt state for completion or fault handling.
- Presence of both direct and `QM_*` banks indicates two launch paths: direct register programming or queue-mediated staging before execution.

## Dependencies
- Compile-time dependency is only on inclusion through the C preprocessor.
- Runtime consumers need MMIO access, field encodings, kernel binary management, and queue-submission logic defined elsewhere.
- Device-wide constants from `goya.h` are relevant to callers sizing resources for one of the eight TPC instances.

## Integration Points
- Integrates with TPC5-specific dispatch code and with the paired `tpc5_qm_regs.h` and `tpc5_cmdq_regs.h` blocks.
- The matching async-event identifiers in `goya_async_events.h` for TPC5 ECC, decode, queue manager, command queue, performance monitor, and kernel errors line up with the control/state exposed here.
- Tensor/QM naming suggests this block is the bridge between high-level compiler/runtime tensor descriptors and hardware launch state.

## Risks
- The amount of repeated tensor and dimension state makes copy/paste or index-selection bugs likely in surrounding code.
- Queue-managed and direct programming banks can diverge if software updates the wrong bank or fails to clear stale values.
- `TPC_EXECUTE` and `TPC_STALL` are order-sensitive controls; misuse can produce non-obvious deadlocks.
- MBIST and bus-user registers should be treated as specialized controls, not general runtime tuning parameters.

## Test/Build Signals
- Compile-time success indicates the macro set is available.
- Runtime coverage should include direct launch, QM-fed launch, interrupt delivery, and error/status inspection for TPC5.
- Regressions from this header usually appear as wrong MMIO offsets referenced by code or as hardware launch failures that only surface under integration testing.
