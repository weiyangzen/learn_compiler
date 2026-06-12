# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_int_process_v12_1.c

## Purpose
This file implements the GFX12.1 KFD event interrupt class. It handles node-aware interrupt filtering for multi-node/XCC-style devices and services CP, SQ, SDMA, VMC, UTCL2, debugger, SMI, fence, and RAS poison-consumption events.

## Important APIs/Data Structures
The exported object is `event_interrupt_class_v12_1`. Core functions are `event_interrupt_isr_v12_1`, `event_interrupt_wq_v12_1`, SQ print helpers, and `event_interrupt_poison_consumption_v12_1`. The file defines GFX12.1 SQ packet masks, including error detail, memory-violation bits, type, SA, privilege, wave, SIMD, and WGP fields. RAS integration uses `RAS_EVENT_LOG`, `amdgpu_ras_mgr_gen_ras_event_seqno`, and `amdgpu_amdkfd_ras_pasid_poison_consumption_handler`.

## Control Flow
The ISR first extracts node ID and VMID and calls `kfd_irq_is_from_node`; interrupts for other nodes are ignored with ratelimited debug output. It then applies KFD VMID filtering, rejects MES queue end-of-pipe fences, logs raw IH data, warns on PASID zero, and accepts only CP, SQ, SDMA trap, fence, VMC, and UTCL2 sources. The workqueue path reports VMC/UTCL2 memory violations to the debugger and SMI. GRBM/GFX handling signals CP end-of-pipe, reports bad opcode packet exceptions and suspends bad MES queues, signals SDMA traps, routes SDMA ECC to poison handling, decodes SQ auto/inst/error packets, and signals 24-bit SQ data events. Non-illegal and non-memory-violation SQ errors trigger poison recovery.

## Dependencies
The file depends on KFD private state, KFD events/debug, SOC15 IH macros, device queue manager hooks, VMC source IDs, SMI event helpers, and `amdgpu_ras_mgr.h`. It uses SOC21 client IDs for GFX12.1 interrupt grouping.

## Integration Points
The node filter integrates with KFD multi-node routing before the generic interrupt FIFO queues the entry. Debugger integration is through `kfd_set_dbg_ev_from_interrupt`; userspace event integration is through `kfd_signal_event_interrupt`; telemetry integration is through `kfd_smi_event_update_vmfault`; recovery integration is through DQM reset callbacks and amdgpu RAS.

## Risks
The node filter is critical: incorrect node ID/VMID matching can drop valid interrupts or double-handle shared IH entries. `WARN_ONCE` for PASID zero is stricter than older generations and can expose firmware regressions. GFX12.1 changes CP end-of-pipe signaling by passing `false` for the final boolean, so semantic drift from older generations should be tested. RAS event sequencing depends on `amdgpu_uniras_enabled`.

## Test/Build Signals
Build signals include availability of GFX12.1 masks and RAS manager APIs. Runtime checks should validate node-local filtering, CP and SDMA event delivery, debugger trap/bad-opcode handling, VM fault SMI emission, and RAS poison flows with and without unified RAS event IDs.
