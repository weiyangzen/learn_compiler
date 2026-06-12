# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/cik_event_interrupt.c

## Purpose

This file implements CIK-era KFD event interrupt filtering and deferred processing. It decides whether an interrupt-ring entry belongs to a KFD VMID/PASID, patches Hawaii VM-fault entries that lack VMID/PASID, and dispatches signals, hardware exception events, and VM fault handling from the workqueue path.

## Important APIs/Data Structures

- `cik_event_interrupt_isr()` is the interrupt-time filter. It inspects `struct cik_ih_ring_entry`, validates VMID/PASID ownership, optionally patches missing Hawaii VM fault metadata, and decides whether the interrupt should be queued.
- `cik_event_interrupt_wq()` is the workqueue handler. It translates accepted interrupt entries into KFD events or fault handling actions.
- `event_interrupt_class_cik` exports the CIK KFD event interrupt class with `.interrupt_isr` and `.interrupt_wq`.
- `struct cik_ih_ring_entry` comes from `cik_int.h` and contains `source_id`, `data`, `ring_id`, and `reserved`.
- Interrupt source IDs handled here include CP end-of-pipe, SDMA trap, SQ interrupt message, CP bad opcode, GFX page invalid fault, and GFX memory protection fault.

## Control Flow

- The ISR casts the raw IH entry to `struct cik_ih_ring_entry`.
- For Hawaii page-invalid or memory-protection faults, it works around missing VMID/PASID by reading VMID from VM fault registers, mapping VMID to PASID, copying the entry into `patched_ihre`, and writing VMID/PASID into `ring_id`.
- For normal entries, it extracts VMID from bits 8-15 of `ring_id` and rejects interrupts outside the KFD VMID range.
- It then extracts PASID from bits 16-31 and rejects zero PASIDs with a one-time firmware warning.
- Accepted source IDs are sent to the workqueue, except VM faults are suppressed when `amdgpu_no_queue_eviction_on_vm_fault` disables queue eviction on VM fault.
- The workqueue signals normal completion/trap/message events, signals hardware exception on CP bad opcode, or handles VM faults by updating SMI state, looking up the process by PASID, evicting the process device, reading GPU VM fault info, and signaling a VM fault event.

## Dependencies

- KFD internals from `kfd_priv.h`, event helpers from `kfd_events.h`, CIK interrupt layout from `cik_int.h`, AMDGPU-KFD bridge calls, and SMI event helpers.
- `dev->kfd2kgd` callbacks provide VMID and PASID mapping information for the Hawaii workaround.
- AMDGPU global `amdgpu_no_queue_eviction_on_vm_fault` controls whether VM fault interrupts trigger KFD eviction handling.
- Process lookup and lifetime are managed through `kfd_lookup_process_by_pasid()` and `kfd_unref_process()`.

## Integration Points

- KFD interrupt infrastructure uses `event_interrupt_class_cik` to hook CIK interrupt handling.
- Event signaling integrates with user-visible KFD event objects through `kfd_signal_event_interrupt()`, `kfd_signal_hw_exception_event()`, and `kfd_signal_vm_fault_event()`.
- VM fault processing integrates with AMDGPU GPUVM through `amdgpu_amdkfd_gpuvm_get_vm_fault_info()`.
- Queue eviction integrates with process-device management through `kfd_evict_process_device()`.
- SMI tooling is notified by `kfd_smi_event_update_vmfault()`.

## Risks

- The VMID and PASID bit layout in `ring_id` is assumed directly; hardware/firmware changes would require corresponding updates.
- The Hawaii workaround depends on bridge callbacks returning correct VMID/PASID mapping at interrupt time.
- VM fault handling evicts process queues before validating nonzero fault info, so ordering must stay aligned with KFD fault semantics.
- Zero PASID interrupts are treated as firmware bugs and dropped; if firmware changes representation, events could be lost.
- Suppressing VM faults with `amdgpu_no_queue_eviction_on_vm_fault` changes whether faults reach the workqueue.

## Test/Build Signals

- Build signal: this file is included by `cik_event_interrupt.o` in the AMDKFD Makefile.
- Interrupt signal: CP EOP and SDMA trap interrupts should signal events using the 28-bit context ID.
- SQ message signal: SQ interrupt messages should signal the low 8 bits of context ID.
- Fault signal: VM faults should update SMI, evict process device queues, and signal VM fault events when fault info is available.
- Hawaii regression signal: VM fault interrupts on Hawaii should be patched with VMID/PASID and accepted only for KFD VMIDs.
