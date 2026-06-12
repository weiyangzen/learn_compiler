# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/tpc7_cfg_regs.h

## Purpose
- Auto-generated configuration map for the `TPC7_CFG` compute core.
- Defines the register-level programming model for TPC7 tensors, kernel launch state, execution control, interrupts, and low-level test hooks.

## Important APIs/Data Structures
- Exports 432 `#define mmTPC7_CFG_*` constants.
- Eight `KERNEL_TENSOR_*` banks each carry base address, padding, config, and five dimensions of size/stride/base-offset state.
- Kernel execution payload includes kernel base address, TID base/size across five dimensions, `KERNEL_SRF_0..31`, kernel config, and sync-object messaging.
- Core control/status registers include buffer base pointers, semaphore/flag registers, status, command/execute/stall, I-cache and SM base addresses, interrupt cause/mask, and TSB/MSS configuration.
- The mirrored `QM_*` bank duplicates tensor, TID, SRF, kernel config, and sync-object state for queue-mediated dispatch.
- `ARUSER`, `AWUSER`, and `FUNC_MBIST_*` expose bus-user tagging and memory-test controls.

## Control Flow
- The header is static data, not executable logic.
- Inferred launch sequence is: prepare tensor descriptors and scalar/thread context, point to kernel code, trigger execution, then observe status and interrupts.
- The `QM_*` duplication suggests queued launches can preload the same logical state without using the direct programming bank.

## Dependencies
- Compile-time dependency is only on macro inclusion.
- Runtime consumers need MMIO helpers, field encodings, kernel image management, and queue orchestration outside this file.
- `goya.h` provides broader device constants that contextualize TPC7 as one of eight TPC engines.

## Integration Points
- Integrates with TPC7 dispatch and the paired `tpc7_qm_regs.h` and `tpc7_cmdq_regs.h` queueing blocks.
- Async-event definitions in `goya_async_events.h` for TPC7 ECC, decode, queue manager, command queue, performance monitoring, and kernel errors align directly with this control surface.
- This register map is where compiler/runtime-generated tensor metadata and kernel entry information become concrete hardware state.

## Risks
- Repeated register families make indexing mistakes easy and hard to notice in review.
- Maintaining both direct and QM-backed launch state introduces stale-state hazards.
- Execution, stall, interrupt, and semaphore controls are synchronization-sensitive and can deadlock or mis-signal if programmed out of order.
- MBIST controls are specialized and should not leak into normal runtime flows.

## Test/Build Signals
- Compile-time signal is only successful macro resolution.
- Hardware tests should cover direct execution, queue-mediated execution, interrupt paths, and status/fault handling for TPC7.
- Breakage typically appears as runtime launch faults or offset mismatches in integration code rather than issues inside this header.
