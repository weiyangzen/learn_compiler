# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v10.c

## Purpose

This file implements the KFD-to-KGD callback set for GFX10 hardware. It handles compute and HIQ queue programming, SDMA queue programming, PASID/VMID mapping, interrupt setup, VM page table base updates, debugger traps, address watches, wait-count packet metadata, and queue reset helpers.

## Important APIs/Data Structures

- `enum hqd_dequeue_request_type` describes dequeue/reset request types used by HQD destroy paths.
- `lock_srbm()`, `unlock_srbm()`, `acquire_queue()`, `get_queue_mask()`, and `release_queue()` serialize access to per-MEC/pipe/queue registers.
- `kgd_program_sh_mem_settings()`, `kgd_set_pasid_vmid_mapping()`, and `kgd_init_interrupts()` program VM memory behavior, PASID mapping, and compute interrupt routing.
- `struct v10_compute_mqd` and `struct v10_sdma_mqd` are used through `get_mqd()` and `get_sdma_mqd()`.
- `kgd_hqd_load()`, `kgd_hiq_mqd_load()`, `kgd_hqd_dump()`, `kgd_hqd_destroy()`, and related SDMA functions implement queue lifecycle.
- Debugger helpers include `kgd_gfx_v10_enable_debug_trap()`, `disable_debug_trap()`, `validate_trap_override_request()`, `set_wave_launch_trap_override()`, `set_wave_launch_mode()`, `set_address_watch()`, and `clear_address_watch()`.
- `gfx_v10_kfd2kgd` exports the full callback table.

## Control Flow

- Queue load acquires the target HQD through SRBM selection, writes MQD fields to hardware registers, optionally reads a user write pointer without page faults, programs doorbells, and activates the queue.
- HIQ load follows a similar path but targets the high-priority queue setup expected by KFD.
- SDMA load/dump/destroy computes SDMA RLC offsets, writes queue state, snapshots registers, and waits for queue drain during destroy.
- Debugger paths program per-VMID trap state and TCP watch registers, preserving previous values when needed.
- `gfx_v10_kfd2kgd` maps KFD operations to local functions, making this file the primary implementation for base GFX10 devices.

## Dependencies

- Includes AMDGPU/KFD bridge headers, GFX10 GC register offsets/masks, ATHUB and OSS register headers, SOC15 common helpers, `v10_structs.h`, and NV/NVD platform register access headers.
- Uses KFD UAPI debugger and preemption-related constants from `<uapi/linux/kfd_ioctl.h>`.
- Depends on the common `read_user_wptr()` macro and AMDGPU MMIO helpers.

## Integration Points

- Consumed by KFD through `gfx_v10_kfd2kgd`.
- `amdgpu_amdkfd_gfx_v10.h` exposes selected debugger, wait-count, and queue reset helpers for reuse by GFX10.3 code.
- Integrates with AMDGPU VM state through page table base programming and PASID/VMID mapping.
- Provides register dumps and queue address helpers used by diagnostics and reset flows.

## Risks

- Queue programming is sensitive to SRBM selection and release; leaving the wrong queue selected can affect later register accesses.
- User write pointer reads intentionally avoid faults and can fail silently if preconditions are not met.
- Debug watchpoint programming must respect watch id stride, address masks, and VMID selection.
- Destroy/reset paths depend on hardware eventually acknowledging dequeue; timeout handling is important for recovery.

## Test/Build Signals

- Build signal: compiling validates generated register names, MQD layout fields, and callback table signatures.
- Runtime signal: compute queue, HIQ, SDMA queue, PASID mapping, VM base update, and interrupt setup are baseline KFD bring-up coverage.
- Debug signal: trap attach/detach, wave launch mode, trap override, address watch, IQ wait-count packet construction, and HQD reset exercise the specialized paths.
