# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v10.c

## Purpose

This file provides GFX10-specific DQM ASIC hooks. It sets SH_MEM defaults for GFX10, computes LDS/scratch flat-memory base fields, disables APE1, leaves SDMA VM address programming unused for SDMAv4+, and selects the GFX10 MQD manager.

## Important APIs/Data Structures

- `device_queue_manager_init_v10` fills the ASIC callback table with GFX10 functions and `mqd_manager_init_v10`.
- `set_cache_memory_policy_v10` writes SH_MEM alignment and initial instruction prefetch fields and derives SH_MEM bases from process apertures.
- `compute_sh_mem_bases_64bit` uses the high 16 bits of `pdd->lds_base` and `pdd->scratch_base`.
- `update_qpd_v10` is a no-op because no extra per-process retry or VM context bits are handled here.
- `init_sdma_vm_v10` sets `sdma_vm_addr` to zero because SDMAv4 onward no longer needs this field.

## Control Flow

- Shared DQM selects this file for GC versions at or above GFX10.1.1 and below GFX11.
- Memory policy configuration sets `SH_MEM_ALIGNMENT_MODE_UNALIGNED` and a fixed prefetch value, clears APE1 base/limit, then stores the computed base register value in the QPD.
- Queue creation invokes `init_sdma_vm_v10` for SDMA queues, which intentionally leaves no generation-specific SDMA VM address.
- MQD allocation and hardware loading are delegated to the GFX10 MQD manager selected by the callback table.

## Dependencies

- Includes GFX10/Navi register offset, mask, and enum headers plus the shared DQM header.
- Depends on process device aperture fields initialized by `kfd_flat_memory.c`.
- Uses MQD manager functionality implemented in the matching GFX10 MQD manager file.

## Integration Points

- `kfd_device_queue_manager.c` invokes these callbacks through `dqm->asic_ops` during process registration, cache policy changes, and SDMA queue creation.
- The computed SH_MEM fields are later written to hardware by `program_sh_mem_settings`.
- The selected MQD manager must match queue MQD layouts expected by GFX10 firmware and hardware schedulers.

## Risks

- The prefetch constant is hard-coded; generation variants that require a different SH_MEM setting must not be routed here blindly.
- APE1 is always disabled in this generation hook, so alternate aperture cache policy arguments are accepted but not represented as CIK/VI did.
- `update_qpd_v10` does not adjust XNACK or retry state, unlike GFX9 and GFX12.1. Per-process retry support must be implemented elsewhere or not expected here.

## Test/Build Signals

- Build signal: GFX10 mask macros and `mqd_manager_init_v10` must resolve.
- Runtime signal: GFX10 compute queue creation should produce nonzero SH_MEM bases from LDS/scratch apertures and zero SDMA VM address.
- Queue and memory tests should confirm that disabling APE1 does not break expected GFX10 flat-memory operation.
