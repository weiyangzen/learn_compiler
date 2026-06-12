# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_int_process_v10.c

## Purpose
This file implements the KFD event interrupt class for GFX10 ASICs. It filters SOC15 interrupt handler entries in hard-interrupt context, then decodes and services selected CP, SDMA, SQ, VMC, VMC1, UTCL2, and process-close fence interrupts from the deferred KFD interrupt workqueue.

## Important APIs/Data Structures
The exported integration object is `event_interrupt_class_v10`, with `interrupt_isr` and `interrupt_wq` callbacks. `event_interrupt_isr_v10` decides whether an IH entry belongs to KFD and should be queued. `event_interrupt_wq_v10` performs deferred processing. The file defines GFX10 SQ interrupt encoding constants for auto, instruction, and error packets and helper macros for debugger doorbell/trap-code extraction. It uses `struct kfd_hsa_memory_exception_data` and `struct kfd_vm_fault_info` when reporting memory violations.

## Control Flow
The ISR callback extracts source ID, client ID, VMID, and PASID using SOC15 macros. It rejects non-KFD VMIDs unless the entry is a process-close fence, rejects unrelated clients, logs raw IH data, rejects PASID zero, and accepts only known signal/fault/debug/fence sources. The workqueue callback branches by client class. CP and shader clients signal end-of-pipe events, decode SQ messages, notify debugger traps on privileged S_SENDMSG packets, and report bad opcode packet errors. SDMA trap sources signal masked context data. VMC, VMC1, and UTCL2 build a device memory violation payload from IH address and ring permission bits. Fence interrupts drain process-close state.

## Dependencies
The file depends on `kfd_events.h`, `kfd_debug.h`, `soc15_int.h`, and `kfd_device_queue_manager.h`. Runtime dependencies include SOC15 IH field encoders, `KFD_IRQ_IS_FENCE`, debugger event helpers, event signaling, and process-close drain handling.

## Integration Points
`kfd_interrupt.c` calls this class through `device_info.event_interrupt_class`. KFD event waiters receive `kfd_signal_event_interrupt` notifications. Debugger consumers receive `kfd_set_dbg_ev_from_interrupt` events for trap and memory violation cases. Process teardown uses the fence path through `kfd_process_close_interrupt_drain`.

## Risks
Bitfield definitions are generation-specific; using GFX9 or GFX11 layouts here would corrupt event data and debugger doorbell extraction. The ISR drops PASID-zero interrupts, so firmware bugs that omit PASID lose events. VM fault permission bits are inferred from ring ID and must match the hardware encoding. Only selected clients are accepted, so new GFX10 interrupt clients require an explicit filter update.

## Test/Build Signals
Build coverage requires this file to compile with the SOC15 and GFX10 register macros. Runtime signals include correct KFD event wakeups for CP end-of-pipe and SDMA trap tests, debugger trap delivery from privileged SQ messages, memory violation debugger events, and absence of unexpected "Bug: No PASID" warnings for valid workloads.
