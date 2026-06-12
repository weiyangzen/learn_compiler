# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/uvd_v6_0.c

## Purpose
This file implements UVD 6.x decode and optional UVD encode-ring support. It handles one UVD instance, a decode ring that can operate in physical or VM mode, up to two HEVC encode rings, firmware/version gating for encode support, interrupt routing, soft-reset staging, and clock/power transitions.

## Important APIs and Data Structures
- `uvd_v6_0_ip_block`, `uvd_v6_2_ip_block`, and `uvd_v6_3_ip_block` export versions 6.0, 6.2, and 6.3 using the same function table.
- `uvd_v6_0_ip_funcs` includes lifecycle, clock/power, clockgating-state, and staged soft-reset callbacks.
- `uvd_v6_0_ring_phys_funcs` and `uvd_v6_0_ring_vm_funcs` cover decode ring behavior before and after VM-mode support.
- `uvd_v6_0_enc_ring_vm_funcs` covers encode rings with HEVC command opcodes, VM flushes, pipeline sync, fences, and end packets.
- `uvd_v6_0_enc_support()` gates encode support by ASIC family and firmware version `FW_1_130_16`.

## Control Flow
`early_init` records one UVD instance, checks UVD harvest fuses for discrete GPUs, installs decode ring functions, conditionally enables two encode rings, and installs IRQ functions. `sw_init` registers the UVD system interrupt and, when encode is supported, two encode general-purpose interrupts. It initializes common UVD state, disables encode rings if firmware/ASIC checks fail, initializes the decode ring, resumes UVD memory, and initializes encode rings named `uvd_enc0` and `uvd_enc1`.

`hw_init` sets clocks, ungates clocking, enables MGCG, tests the decode ring, configures semaphores, then tests each encode ring. The encode IB test submits a create message followed by a destroy message against `adev->uvd.ib_bo` and waits on a fence. `start` programs VCPU cache BARs, resets UVD subblocks, boots the VCPU, configures the RBC decode ring, then programs the two encode ring bases/sizes when encode is enabled.

Decode VM submissions include VMID programming, TLB flush emission through `amdgpu_gmc_emit_flush_gpu_tlb`, scratch register invalidation requests, and pipeline sync through fence memory. Encode VM submissions use HEVC commands for IB execution, PTB updates, TLB flushes, waits, fences, and trap/end commands. Interrupt processing dispatches source 124 to the decode ring, 119 to encode ring 0, and 120 to encode ring 1, reporting unexpected encode interrupts when support is disabled.

Soft reset is staged: `check_soft_reset` records SRBM reset bits based on SRBM/UVD status, `pre_soft_reset` stops hardware, `soft_reset` toggles SRBM reset bits, and `post_soft_reset` restarts UVD.

## Dependencies
The file depends on AMDGPU core/common UVD headers, UVD 6.0 registers, OSS 2.0, SMU 7.1.3, BIF 5.1, GMC 8.1, VI helpers, VISLANDS interrupt IDs, firmware version data in `adev->uvd`, ring/job/IB helpers, DMA fences, and HEVC encode command constants from the common UVD layer.

## Integration Points
AMDGPU ASIC setup chooses one of the exported 6.x descriptors. Common UVD code owns firmware and shared decode parsing. The scheduler uses separate ring function tables for physical decode, VM decode, and VM encode. IRQ registration and fence processing connect hardware traps to AMDGPU synchronization. PM integration uses DPM/ASIC clocks and SMC power status.

## Risks
- Encode-ring enablement depends on both ASIC type and firmware version; stale firmware silently disables encode rings.
- `set_interrupt_state` remains a TODO while actual interrupt control is done in startup.
- VM-mode frame-size accounting must match emitted TLB/pipeline/fence command sequences.
- Soft-reset state is stored in `adev->uvd.inst->srbm_soft_reset`; stale state can skip or repeat reset paths.
- Encode tests allocate jobs and fences; error paths must keep job/fence lifetime correct.
- The physical/VM mode split by ASIC type must stay aligned with memory-management expectations.

## Test and Build Signals
Success is logged as either `"UVD initialized successfully."` or `"UVD and UVD ENC initialized successfully."`, plus `"UVD is enabled in VM mode"` or `"physical mode"` and `"UVD ENC is enabled in VM mode"`. Failure signals include disabled encode logs, unhandled interrupts, ring test timeouts, create/destroy IB test failures, and `"UVD not responding"`. Build signals include matching ring callback signatures for VM operations and the presence of UVD 6.0/SMU/GMC register definitions.
