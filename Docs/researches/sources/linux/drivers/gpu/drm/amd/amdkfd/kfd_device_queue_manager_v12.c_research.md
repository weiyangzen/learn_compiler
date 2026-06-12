# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v12.c

## Purpose

This file provides GFX12.0 DQM ASIC hooks. It supplies SH_MEM base/config setup, SDMAv4+ SDMA VM behavior, and MQD manager selection for GC 12.0 devices while leaving newer GFX12.1-specific retry and VM context behavior to the separate v12.1 file.

## Important APIs/Data Structures

- `device_queue_manager_init_v12` installs GFX12.0 callbacks and `mqd_manager_init_v12`.
- `set_cache_memory_policy_v12` sets SH_MEM alignment and initial instruction prefetch defaults, disables APE1, and computes base fields.
- `compute_sh_mem_bases_64bit` encodes high 16-bit LDS and scratch aperture positions.
- `update_qpd_v12` is a no-op.
- `init_sdma_vm_v12` sets queue SDMA VM address to zero for SDMAv4+ behavior.

## Control Flow

- Shared DQM selects this file when `KFD_GC_VERSION` is at least 12.0.0 but below 12.1.0.
- Cache policy requests store the standard modern SH_MEM config in the QPD and clear alternate aperture base/limit.
- Queue creation for SDMA types invokes the SDMA VM hook, which intentionally performs no hardware address encoding.
- The shared DQM then uses the GFX12 MQD manager returned by `mqd_manager_init_v12` for queue-specific MQD work.

## Dependencies

- Includes GFX12.0 SH mask definitions, SoC24 enums, and the common DQM header.
- Depends on `kfd_flat_memory.c` for process aperture values and on GFX12 MQD manager definitions.
- Shared DQM code writes the QPD fields to hardware and handles all scheduler modes.

## Integration Points

- Used by `device_queue_manager_init` for GC 12.0 devices during node setup.
- `program_sh_mem_settings` consumes the SH_MEM fields generated here.
- Queue creation, update, CRIU restore, eviction, and debug checkpoint flows all use the GFX12 MQD manager chosen here.

## Risks

- The GFX12.0 and GFX12.1 split matters. Routing a 12.1 device here would miss VM context retry-permission updates and different private-base encoding.
- Alternate aperture cache policy parameters are not encoded, so this file should not be used for hardware that requires APE1 programming.
- No-op QPD updates mean dynamic per-process policy changes cannot be handled in this file without new code.

## Test/Build Signals

- Build signal: GFX12.0 mask macros and `mqd_manager_init_v12` must resolve.
- Runtime signal: GC 12.0 queue workloads should see valid SH_MEM base programming and zero SDMA VM addresses.
- Regression tests should verify GC 12.1 hardware is selected into the v12.1 file, not this one.
