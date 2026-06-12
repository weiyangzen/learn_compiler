# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v10_3.c

## Purpose

This file implements the KFD-to-KGD callback table for GFX10.3 hardware. It provides generation-specific queue, interrupt, PASID/VMID, SDMA, wave-control, ATC mapping, VM base, and trap-handler programming while reusing base GFX10 debugger, wait-count, and HQD reset helpers.

## Important APIs/Data Structures

- `lock_srbm()`, `unlock_srbm()`, `acquire_queue()`, `get_queue_mask()`, and `release_queue()` select and protect per-queue register access.
- `program_sh_mem_settings_v10_3()`, `set_pasid_vmid_mapping_v10_3()`, and `init_interrupts_v10_3()` configure VM memory, PASID mappings, and interrupts.
- `get_sdma_rlc_reg_offset()` maps SDMA engine/queue to GFX10.3 register offsets.
- `hqd_load_v10_3()`, `hiq_mqd_load_v10_3()`, `hqd_dump_v10_3()`, `hqd_destroy_v10_3()`, and SDMA counterparts manage queue lifecycle.
- `wave_control_execute_v10_3()`, `get_atc_vmid_pasid_mapping_info_v10_3()`, `set_vm_context_page_table_base_v10_3()`, and `program_trap_handler_settings_v10_3()` cover control and VM/debug support.
- `gfx_v10_3_kfd2kgd` exports the callback set.

## Control Flow

- KFD operations enter through `gfx_v10_3_kfd2kgd`.
- Queue load functions decode v10 MQDs, select the relevant SRBM queue, write register state, program doorbells, read user write pointers when needed, and activate queues.
- SDMA functions compute per-engine offsets, load or dump queue registers, and destroy queues by requesting dequeue and polling for completion.
- VM and interrupt functions program memory aperture, PASID/VMID, page table, and interrupt state before queues run.
- Debugger operations that do not differ from base GFX10 are delegated to `kgd_gfx_v10_*` helpers declared in the GFX10 header.

## Dependencies

- Includes `amdgpu_amdkfd.h`, `amdgpu_amdkfd_gfx_v10.h`, GFX10.3 register headers, SOC15 common helpers, and `v10_structs.h`.
- Uses the KFD ioctl UAPI constants for preemption/debug semantics.
- Depends on base GFX10 helper implementations for trap, address watch, wait-count, HQD reset, and SDMA doorbell callbacks.

## Integration Points

- `gfx_v10_3_kfd2kgd` is selected for GFX10.3 KFD-capable devices.
- Reuses base GFX10 helper APIs where register semantics remain compatible.
- Provides generation-specific queue and VM plumbing to KFD without changing the higher-level KFD scheduler interface.

## Risks

- Sharing GFX10 debugger helpers is correct only if GFX10.3 register semantics match those helpers.
- SRBM queue selection and per-instance register offsets are frequent sources of wrong-queue programming.
- Destroy paths can time out if hardware dequeue state or polling offsets are wrong.
- ATC VMID/PASID lookup must match how faults and address translations are attributed.

## Test/Build Signals

- Build signal: compilation catches callback-table and shared-helper signature mismatches.
- Runtime signal: compute queue, HIQ, SDMA queue, PASID mapping, VM base programming, and interrupt initialization are core bring-up tests.
- Debug signal: inherited GFX10 trap/watch functions plus local trap-handler programming should work under KFD debugger scenarios.
