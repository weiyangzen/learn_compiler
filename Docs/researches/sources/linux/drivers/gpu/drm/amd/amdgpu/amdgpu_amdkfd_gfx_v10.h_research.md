# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v10.h

## Purpose

This header declares selected GFX10 KFD-to-KGD helpers that are implemented in `amdgpu_amdkfd_gfx_v10.c` and reused by adjacent GFX10-family implementations. The exposed surface is mostly debugger, wait-count, HQD reset/address, and SDMA doorbell functionality.

## Important APIs/Data Structures

- Debug trap APIs: `kgd_gfx_v10_enable_debug_trap()`, `kgd_gfx_v10_disable_debug_trap()`, and `kgd_gfx_v10_validate_trap_override_request()`.
- Trap and wave launch APIs: `kgd_gfx_v10_set_wave_launch_trap_override()` and `kgd_gfx_v10_set_wave_launch_mode()`.
- Address watch APIs: `kgd_gfx_v10_set_address_watch()` and `kgd_gfx_v10_clear_address_watch()`.
- Wait-count APIs: `kgd_gfx_v10_get_iq_wait_times()` and `kgd_gfx_v10_build_dequeue_wait_counts_packet_info()`.
- Queue helpers: `kgd_gfx_v10_hqd_get_pq_addr()`, `kgd_gfx_v10_hqd_reset()`, and `kgd_gfx_v10_hqd_sdma_get_doorbell()`.
- No structures are declared; all state is passed through `struct amdgpu_device`, VMID, queue ids, and scalar register values.

## Control Flow

- This header does not execute code.
- It enables GFX10.3 and similar files to plug shared GFX10 debugger and reset helpers into their own `kfd2kgd_calls` tables while keeping queue-load implementations local.

## Dependencies

- Depends on `struct amdgpu_device` and fixed-width integer types supplied by includers.
- Semantically tied to the callback signatures expected by `struct kfd2kgd_calls`.
- Depends on the implementation in `amdgpu_amdkfd_gfx_v10.c`.

## Integration Points

- Included by GFX10-family source files that reuse base GFX10 debugger and HQD utilities.
- Acts as a narrow internal API that avoids duplicating trap/watch/wait-count logic across related hardware generations.

## Risks

- Prototype drift breaks all reuse sites at build time.
- Exposing only part of the GFX10 implementation means callers must understand which callbacks are safe to reuse and which require generation-specific versions.
- Queue id and instance parameters must retain the same meaning across reuse targets.

## Test/Build Signals

- Build signal: any GFX10-family file that includes this header validates signatures against callback-table assignment.
- Runtime signal: reused debugger, wait-count, HQD reset, and SDMA doorbell operations on GFX10.3-style hardware confirm the shared API remains valid.
