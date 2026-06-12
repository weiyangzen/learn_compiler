# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_int_process_v11.c

## Purpose
This file implements KFD interrupt filtering and deferred handling for GFX11/SOC21-class devices. It extends the GFX10 pattern with GFX11 SQ bit layouts, VMC/GFX UTCL2 fault handling, SMI VM fault reporting, MES fence filtering, bad-queue suspension, and poison-consumption recovery.

## Important APIs/Data Structures
The exported object is `event_interrupt_class_v11`. Key functions are `event_interrupt_isr_v11`, `event_interrupt_wq_v11`, SQ logging helpers, and `event_interrupt_poison_consumption_v11`. Data structures include `struct kfd_hsa_memory_exception_data`, `struct kfd_vm_fault_info`, and `struct kfd_process` poison state. The file defines GFX11 SQ auto, wave, and error packet masks plus debugger extraction macros for trap code, bad opcode EC, and doorbell ID.

## Control Flow
The ISR accepts interrupts only from KFD VMIDs or KFD fence sources, rejects MES queue fence end-of-pipe entries by checking `AMDGPU_FENCE_MES_QUEUE_FLAG`, logs IH data, rejects PASID zero, and returns true only for CP end-of-pipe, SQ message, CP bad opcode, SOC21 SDMA trap, fences, and VMC or GFX UTCL2 faults when queue eviction on VM fault is enabled. The workqueue handler first services VMC/GFX UTCL2 faults by building debugger memory violation data and sending an SMI VM fault event. GRBM/GFX paths handle CP events, bad opcodes, SDMA traps/ECC, and SQ messages. Non-illegal-instruction/non-memory-violation SQ errors trigger poison-consumption handling. Fence interrupts drain process-close state.

## Dependencies
Includes cover KFD private state, events, SOC15 IH decoding, queue manager operations, VMC source IDs, SMI events, and debugger hooks. Poison handling depends on queue reset callbacks in `dev->dqm->ops`, KFD process lookup/refcounting, and amdgpu RAS poison-consumption handlers.

## Integration Points
`kfd_interrupt.c` calls this class through device info. Queue management integrates through `kfd_dqm_suspend_bad_queue_mes` for bad opcode packets and optional `reset_queues` during poison handling. User-facing observability is via KFD events, debugger exceptions, poison-consumed events, and SMI VM fault events.

## Risks
GFX11 SQ field extraction has distinct SH/WGP/SIMD layouts; mistakes can misroute debugger trap or error data. Poison handling sets a per-process atomic flag, so missing or incorrect PASID lookup can suppress recovery or duplicate resets. The VM fault filter respects `amdgpu_no_queue_eviction_on_vm_fault`; tests must cover both policy settings. MES queue flag filtering must not suppress normal KFD end-of-pipe signals.

## Test/Build Signals
Compile signals are availability of SOC21 client/source IDs and GFX11 register masks. Runtime validation should cover CP end-of-pipe event signaling, bad opcode debugger notification plus MES bad queue suspension, SDMA trap events, VM fault SMI updates, and RAS poison paths for SQ/SDMA ECC sources.
