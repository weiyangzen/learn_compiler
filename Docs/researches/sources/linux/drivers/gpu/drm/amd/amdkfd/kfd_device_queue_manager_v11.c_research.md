# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v11.c

## Purpose

This file provides GFX11-specific DQM ASIC hooks. It mirrors the modern SDMAv4+ pattern: set SH_MEM alignment and prefetch defaults, compute LDS/scratch bases from process apertures, disable APE1, keep SDMA VM address zero, and select the GFX11 MQD manager.

## Important APIs/Data Structures

- `device_queue_manager_init_v11` installs GFX11 callbacks and `mqd_manager_init_v11`.
- `set_cache_memory_policy_v11` initializes QPD SH_MEM config and base registers.
- `compute_sh_mem_bases_64bit` encodes high bits from `pdd->lds_base` and `pdd->scratch_base`.
- `update_qpd_v11` performs no extra QPD mutation.
- `init_sdma_vm_v11` records that SDMA VM address programming is not needed on SDMAv4 onward.

## Control Flow

- Shared DQM selects this file for GC versions at or above GFX11 and below GFX12.
- Cache policy setup writes unaligned SH_MEM mode, an initial instruction prefetch value of 3, zero APE1 base/limit, and computed SH_MEM bases.
- SDMA queue creation calls the generation hook and receives a zero `sdma_vm_addr`.
- Queue MQD behavior flows through `mqd_manager_init_v11` and the shared create/update/destroy logic.

## Dependencies

- Includes GFX11 register offset/mask headers, SoC21 enums, and the shared DQM header.
- Depends on `kfd_flat_memory.c` aperture choices and on process device data carrying LDS/scratch base addresses.
- Requires the matching GFX11 MQD manager implementation.

## Integration Points

- Used by the shared DQM operation table for process registration, memory policy, and SDMA queue setup on GFX11 hardware.
- SH_MEM fields computed here are consumed by `program_sh_mem_settings` before queues execute.
- The selected MQD manager integrates with HWS, MES, and no-HWS paths depending on device scheduling mode.

## Risks

- This file intentionally ignores alternate aperture arguments; callers expecting APE1-style cache policy changes will not get generation-specific aperture programming.
- A no-op `update_qpd_v11` means per-process retry/XNACK adjustments are not handled here.
- Incorrect GC routing could give GFX11 hardware an MQD manager or SH_MEM encoding meant for another generation.

## Test/Build Signals

- Build signal: GFX11 masks and `mqd_manager_init_v11` must compile in the amdkfd build.
- Runtime signal: GFX11 queue creation should initialize SH_MEM base fields and run SDMA queues with `sdma_vm_addr` zero.
- Integration tests should cover both HWS/MES scheduling and memory policy calls on GFX11 devices.
