# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_int_process_v9.c

## Purpose
This file implements KFD interrupt filtering and deferred processing for GFX9, including a specialized GFX 9.4.3 class for node-aware routing. It handles legacy GFX9 SQ packet layouts, NO_HWS PASID patching, CP/SDMA/SQ/VMC events, SMI VM fault reporting, debugger events, and detailed RAS poison-consumption recovery.

## Important APIs/Data Structures
The exported objects are `event_interrupt_class_v9` and `event_interrupt_class_v9_4_3`. Main functions include `event_interrupt_isr_v9`, `event_interrupt_wq_v9`, `event_interrupt_isr_v9_4_3`, `context_id_expected`, and `event_interrupt_poison_consumption_v9`. The file defines GFX9 SQ interrupt fields, `KFD_CONTEXT_ID_GET_SQ_INT_DATA`, debugger doorbell/trap macros, and bad-opcode extraction.

## Control Flow
The base ISR validates KFD VMID, allowed client IDs, and fence exceptions. In NO_HWS mode, if PASID is absent it patches a copied IH entry using `dev->dqm->vmid_pasid[vmid]`. It warns and drops PASID-zero entries, and ignores bogus zero-context CP end-of-pipe interrupts on firmware that is expected to provide valid context IDs. Accepted sources include CP end-of-pipe, SDMA trap/ECC, SQ messages, CP bad opcode, fences, and VM faults unless queue eviction is disabled. The workqueue path signals CP/SDMA events, decodes SQ messages into 24-bit interrupt data, delivers debugger traps, treats selected SQ/SDMA/VMC poison sources as RAS events, reports VM faults to debugger and SMI, and drains process-close fences. The 9.4.3 ISR wraps the base ISR with `kfd_irq_is_from_node`.

## Dependencies
Dependencies include KFD private state, KFD events/debug/SMI, SOC15 IH decoding, device queue manager state, `amdgpu_ras.h`, and `amdgpu_ras_mgr.h`. Firmware version and IP version checks determine context ID expectations and poison reset mode.

## Integration Points
The class is selected by KFD device info for GFX9 ASICs. It integrates with DQM scheduler policy for NO_HWS PASID repair, KFD debugger events, SMI VM fault updates, process-close drains, and amdgpu RAS event marking and poison-consumption handling.

## Risks
PASID patching mutates a copied IH entry and depends on VMID-to-PASID state being current. Firmware-version gates for context ID filtering can drop valid events if thresholds are wrong. RAS reset mode depends on GC/SDMA IP and PM firmware versions. GFX9 SQ data spans context_id0 and context_id1, so bit extraction errors directly affect event IDs and debugger trap routing.

## Test/Build Signals
Useful runtime signals include NO_HWS PASID patch behavior, CP end-of-pipe event wakeups without bogus zero-context scans, SDMA and SQ trap event delivery, VM fault SMI updates, and poison events across GFX, MMHUB, and SDMA client IDs. Build coverage needs the SOC15, RAS, and GFX9 register definitions used by the macros.
