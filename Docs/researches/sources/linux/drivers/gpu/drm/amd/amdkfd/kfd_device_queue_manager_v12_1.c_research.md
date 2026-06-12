# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v12_1.c

## Purpose

This file provides GFX12.1-specific DQM ASIC hooks. It programs QPD SH_MEM and VM context control for the 12.1 register layout, handles per-process XNACK retry permission, encodes the new private-base shift, leaves SDMA VM address unused, and selects the GFX12.1 MQD manager.

## Important APIs/Data Structures

- `device_queue_manager_init_v12_1` installs `update_qpd_v12_1`, `init_sdma_vm_v12_1`, and `mqd_manager_init_v12_1`.
- `update_qpd_v12_1` initializes SH_MEM config, sets F8 mode, imports `vm_cntx_cntl` from the GFXHUB VM hub, and toggles retry-disable state based on process XNACK.
- `compute_sh_mem_bases_64bit` uses `pdd->lds_base >> 48` for shared base and `pdd->scratch_base >> 58` for private base, then applies explicit register shifts.
- `init_sdma_vm_v12_1` sets `sdma_vm_addr` to zero.
- This table does not provide `set_cache_memory_policy`, so the shared DQM cache policy wrapper treats it as a successful no-op.

## Control Flow

- Shared DQM selects this file for GC versions at or above 12.1.0.
- Process registration or other QPD update paths call `update_qpd_v12_1`, which first captures GFXHUB VM context defaults, initializes SH_MEM config if needed, then applies per-process retry state.
- If per-process XNACK is supported and disabled, retry is disabled in SH_MEM and the VM context retry permission bit is cleared. If enabled, both are restored.
- Queue creation calls the SDMA hook for SDMA queues and delegates MQD work to the GFX12.1 MQD manager.

## Dependencies

- Includes GFX12.1 SH masks, SoC v1 enum definitions, and the shared DQM header.
- Depends on amdgpu `adev->vmhub[AMDGPU_GFXHUB(0)].vm_cntx_cntl` layout and `GCVM_CONTEXT0_CNTL__RETRY_PERMISSION_OR_INVALID_PAGE_FAULT__SHIFT`.
- Requires process device data with LDS/scratch apertures and process-level `xnack_enabled` state.

## Integration Points

- `device_queue_manager_init` routes GFX12.1 nodes here, so all queues on that generation use this QPD encoding and MQD manager.
- `add_queue_mes` passes `qpd->vm_cntx_cntl` to MES, making the VM context control updated here part of MES queue admission.
- `program_sh_mem_settings` consumes the generated SH_MEM fields for hardware programming.
- Per-process XNACK policy flows from KFD process state into queue execution through this file.

## Risks

- The private-base calculation differs from earlier generations. Reusing older `>> 48` private-base encoding would misplace scratch/private aperture state.
- Missing `set_cache_memory_policy` means user-requested cache policy changes cannot affect SH_MEM through the shared cache policy path.
- VM context retry permission must stay synchronized with SH_MEM retry disable, especially when process XNACK state changes.
- The code assumes GFXHUB instance 0 is the correct source for `vm_cntx_cntl`.

## Test/Build Signals

- Build signal: GFX12.1 mask macros, VM context retry macros, and `mqd_manager_init_v12_1` must resolve.
- Runtime signal: GC 12.1 process registration should set `qpd->vm_cntx_cntl` and SH_MEM bases before queues are mapped.
- XNACK tests should verify retry-disable bit and VM context retry permission move together for enabled and disabled processes.
