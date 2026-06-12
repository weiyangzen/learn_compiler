# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v7.c

## Purpose

This file implements the KFD-to-KGD callback table for GFX7/CIK-era hardware. It programs compute queues, SDMA queues, PASID/VMID mappings, interrupts, scratch and VM state, wave control, VM fault VMID reading, and register dumps using GFX7 register definitions.

## Important APIs/Data Structures

- `enum hqd_dequeue_request_type` and the local dequeue constants describe HQD destroy requests.
- `lock_srbm()`, `unlock_srbm()`, `acquire_queue()`, and `release_queue()` select and release MEC pipe/queue register access.
- `kgd_program_sh_mem_settings()`, `kgd_set_pasid_vmid_mapping()`, and `kgd_init_interrupts()` configure VM memory, PASID mapping, and interrupt routing.
- `struct cik_mqd` and `struct cik_sdma_rlc_registers` are accessed through `get_mqd()` and `get_sdma_mqd()`.
- `kgd_hqd_load/dump/destroy()` and `kgd_hqd_sdma_load/dump/is_occupied/destroy()` manage compute and SDMA queues.
- `kgd_wave_control_execute()`, `get_atc_vmid_pasid_mapping_info()`, `set_scratch_backing_va()`, `set_vm_context_page_table_base()`, and `read_vmid_from_vmfault_reg()` cover wave, VM, scratch, and fault support.
- `gfx_v7_kfd2kgd` exports the callback table.

## Control Flow

- Queue creation selects the target HQD through SRBM, writes MQD state, programs pointers and doorbells, and activates the queue.
- SDMA queue creation writes SDMA RLC register state from the MQD and enables the queue.
- Destroy paths request dequeue/reset and poll until inactive or timeout.
- VM/PASID setup occurs before queue execution so faults and address translations can be attributed correctly.
- The callback table exposes only the operations supported by this older hardware generation; debugger trap callbacks are absent.

## Dependencies

- Includes AMDGPU/KFD bridge headers, GFX7/CIK register headers, CIK structures, and relevant OSS/GMC definitions visible in the file.
- Uses AMDGPU MMIO helpers and KFD callback contracts.
- Uses `read_user_wptr()` for page-fault-disabled user write pointer reads.

## Integration Points

- `gfx_v7_kfd2kgd` is selected for CIK/GFX7 KFD devices.
- Scratch backing and VM context base callbacks connect KFD process memory setup to AMDGPU VM hardware.
- VM fault VMID reading integrates with KFD fault handling on this generation.

## Risks

- Older register layouts have different MQD and SDMA structures from later generations; using newer assumptions would corrupt queue state.
- Destroy timeouts can occur if dequeue request values or polling registers are wrong.
- Fault VMID reading is generation-specific and must match fault register layout.
- Lack of newer debugger callbacks means upper layers must not assume debug feature parity.

## Test/Build Signals

- Build signal: compilation validates CIK register and MQD symbols.
- Runtime signal: compute queue, SDMA queue, PASID mapping, VM page table base, scratch backing, wave control, and VM fault handling exercise the main paths.
- Diagnostic signal: HQD and SDMA dumps should reflect active queue MQD state.
