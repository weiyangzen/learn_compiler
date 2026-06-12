# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v11.c

## Purpose

This file implements KFD-to-KGD callbacks for GFX11 hardware. It covers compute and HIQ queues, SDMA queues, VM/PASID setup, interrupts, wave control, debugger trap controls, address watches, queue address/reset helpers, and the exported `gfx_v11_kfd2kgd` table.

## Important APIs/Data Structures

- `lock_srbm()`, `unlock_srbm()`, `acquire_queue()`, `get_queue_mask()`, and `release_queue()` control per-queue register selection.
- `program_sh_mem_settings_v11()`, `set_pasid_vmid_mapping_v11()`, and `init_interrupts_v11()` configure VM memory, PASID mapping, and interrupts.
- `struct v11_compute_mqd` and `struct v11_sdma_mqd` are used through local MQD cast helpers.
- `hqd_load_v11()`, `hiq_mqd_load_v11()`, `hqd_dump_v11()`, `hqd_destroy_v11()`, and SDMA equivalents manage queue state.
- `wave_control_execute_v11()` issues wave commands.
- `kgd_gfx_v11_enable_debug_trap()`, `disable_debug_trap()`, `validate_trap_override_request()`, trap mask mapping helpers, `set_wave_launch_trap_override()`, `set_wave_launch_mode()`, `set_address_watch()`, and `clear_address_watch()` implement debugger support.
- `gfx_v11_kfd2kgd` wires the callbacks into KFD.

## Control Flow

- Queue setup starts with VM/PASID and interrupt programming, then HQD load writes MQD-derived state into selected queue registers and activates the queue.
- SDMA queue paths load or dump SDMA RLC registers and request queue destruction with timeout-based polling.
- Debug trap flow validates requests, maps software trap masks to GFX11 hardware bits, programs per-VMID control, and manages address watch registers.
- Unlike earlier generations, the callback table sets `.get_atc_vmid_pasid_mapping_info = NULL`, so callers must not expect this generation to provide that lookup through the callback.

## Dependencies

- Includes Linux MMU context support, AMDGPU/KFD bridge headers, GFX11 GC and OSS register headers, SOC15/SOC21 helpers, `v11_structs.h`, and KFD ioctl UAPI definitions.
- Depends on AMDGPU MMIO and SRBM helper macros for register access.
- Uses the common user write-pointer read pattern from the bridge header.

## Integration Points

- `gfx_v11_kfd2kgd` is the generation callback table consumed by KFD device setup.
- Queue lifecycle integrates with the KFD scheduler and MQD allocation code through the opaque MQD pointers.
- Debugger callbacks integrate with KFD process debugging, wave launch control, and address watchpoint setup.

## Risks

- GFX11 uses different trap mask layout from earlier generations; mapping helpers must stay consistent with both KFD software masks and hardware fields.
- Missing ATC VMID/PASID lookup is explicit in the callback table and must be tolerated by upper layers.
- MQD layout mismatch causes incorrect queue base, doorbell, or control programming.
- SDMA and compute queue destroy paths depend on hardware acknowledgement and correct timeout behavior.

## Test/Build Signals

- Build signal: compiling validates GFX11 register symbols, MQD fields, and callback signatures.
- Runtime signal: compute/HIQ/SDMA queue lifecycle, PASID mapping, VM base updates, and interrupts validate core operation.
- Debug signal: trap override, wave launch mode, and address watch tests validate GFX11-specific debugger code.
