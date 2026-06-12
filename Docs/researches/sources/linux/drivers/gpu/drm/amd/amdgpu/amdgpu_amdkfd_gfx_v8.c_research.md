# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v8.c

## Purpose

This file implements KFD-to-KGD callbacks for GFX8/VI hardware. It provides queue management, SDMA management, PASID/VMID mapping, interrupt setup, wave control, ATC mapping lookup, scratch backing, VM page table base programming, and the `gfx_v8_kfd2kgd` callback table.

## Important APIs/Data Structures

- `lock_srbm()`, `unlock_srbm()`, `acquire_queue()`, and `release_queue()` select the target queue register context.
- `kgd_program_sh_mem_settings()`, `kgd_set_pasid_vmid_mapping()`, and `kgd_init_interrupts()` program address-space and interrupt state.
- `struct vi_mqd` and `struct vi_sdma_mqd` are accessed through local cast helpers.
- `kgd_hqd_load/dump/is_occupied/destroy()` and `kgd_hqd_sdma_load/dump/is_occupied/destroy()` implement compute and SDMA queue lifecycle.
- `get_atc_vmid_pasid_mapping_info()`, `kgd_wave_control_execute()`, `set_scratch_backing_va()`, and `set_vm_context_page_table_base()` expose VM and wave controls.
- `kgd_hqd_sdma_get_doorbell()` extracts SDMA doorbell information.
- `gfx_v8_kfd2kgd` is the exported callback table.

## Control Flow

- KFD dispatches through `gfx_v8_kfd2kgd`.
- Compute queue load writes VI MQD fields into the selected HQD registers, programs queue pointers/doorbells, and activates the queue.
- SDMA load derives register offsets from the VI SDMA MQD, writes queue state, and enables the SDMA queue.
- Dump and occupancy paths read queue registers to report or compare active queue state.
- Destroy paths issue dequeue/reset requests and poll for inactive status before returning.
- VM setup callbacks program SH memory, PASID/VMID, scratch backing, and page table base state used by queues.

## Dependencies

- Includes AMDGPU/KFD bridge headers, `gfx_v8_0.h`, GCA/GMC/OSS generated register definitions, `vi_structs.h`, and `vid.h`.
- Uses AMDGPU register access helpers and the common KFD callback ABI.
- Uses page-fault-disabled write pointer reads through the common bridge header.

## Integration Points

- Provides GFX8 hardware support to KFD via `gfx_v8_kfd2kgd`.
- Integrates KFD scheduler queue state with AMDGPU register programming for VI devices.
- VM and scratch callbacks connect KFD process setup to GFX8 memory hardware.

## Risks

- VI MQD layouts and register fields differ from GFX7 and GFX9; cross-generation assumptions are risky.
- Queue occupancy checks compare hardware state to MQD addresses and can misidentify active queues if address fields are wrong.
- SDMA destroy and compute destroy rely on polling hardware state under timeout pressure.
- No modern debugger callback set is present, so feature discovery must respect the callback table.

## Test/Build Signals

- Build signal: successful compilation validates VI register and MQD names.
- Runtime signal: compute/SDMA queue lifecycle, PASID mapping, interrupt setup, VM base, scratch backing, and wave control validate the implementation.
- Diagnostic signal: HQD and SDMA dumps should match programmed queue state.
