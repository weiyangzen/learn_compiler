# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v9.c

## Purpose

This file provides GFX9-specific DQM ASIC hooks. It configures SH_MEM for GFX9, handles noretry and per-process XNACK retry-disable state, enables special F8/precision modes for selected IP versions, disables APE1, removes SDMA VM address programming for SDMAv4, and selects the GFX9 MQD manager.

## Important APIs/Data Structures

- `device_queue_manager_init_v9` installs the GFX9 ASIC operation callbacks and `mqd_manager_init_v9`.
- `set_cache_memory_policy_v9` initializes SH_MEM config during cache policy setup.
- `update_qpd_v9` updates QPD SH_MEM state during process registration and applies per-process XNACK policy when supported.
- `compute_sh_mem_bases_64bit` derives shared and private base fields from high 16 bits of LDS and scratch aperture addresses.
- `init_sdma_vm_v9` sets `sdma_vm_addr` to zero because SDMAv4 no longer needs old SDMA VM encoding.

## Control Flow

- Shared DQM selects this file for GC versions at or above GFX9 and below GFX10.1.1.
- Cache policy setup writes unaligned SH_MEM mode, optional retry-disable for noretry devices, F8 mode on GFX9.4.3/9.4.4, precision mode on GFX9.5.0 when requested, clears APE1, and computes SH_MEM bases.
- QPD update initializes SH_MEM if absent, adjusts retry-disable according to `pdd->process->xnack_enabled`, then recomputes SH_MEM bases.
- SDMA queue creation calls the SDMA VM hook, which records zero for the MQD property.

## Dependencies

- Includes Vega10 enum and GC 9.4.3 mask headers plus the shared DQM header.
- Depends on `KFD_SUPPORT_XNACK_PER_PROCESS`, `KFD_GC_VERSION`, process `xnack_enabled`, and process `misc_process_properties`.
- Requires aperture values initialized by `kfd_flat_memory.c` and MQD logic supplied by `mqd_manager_init_v9`.

## Integration Points

- Used by shared DQM for process registration, cache policy setup, SDMA queue creation, and MQD manager construction on GFX9-class devices.
- SH_MEM values are written later through shared `program_sh_mem_settings`.
- GFX9 per-process XNACK state affects queue execution through the retry-disable bit programmed here.
- Precision mode for GFX9.5.0 reflects process flags that can be supplied during process setup.

## Risks

- Retry-disable behavior combines device noretry, per-process XNACK, and IP-specific flags. Incorrect ordering can override the intended process policy.
- GFX9.4.3/9.4.4 F8 mode and GFX9.5.0 precision mode are IP-specific and should not bleed into other generations.
- APE1 is disabled despite alternate cache policy arguments, which differs from CIK/VI behavior.
- `update_qpd_v9` contains a redundant assignment to `pdd`; harmless, but it signals this path should be kept simple and audited carefully when modified.

## Test/Build Signals

- Build signal: GFX9 masks and `mqd_manager_init_v9` must compile.
- Runtime signal: GFX9 queue creation should set SH_MEM bases, clear APE1, and keep SDMA VM address zero.
- XNACK tests should confirm retry-disable is cleared for XNACK-enabled processes and set for XNACK-disabled processes on supported devices.
- IP-specific testing should cover GFX9.4.3/9.4.4 F8 mode and GFX9.5.0 high-precision process flag behavior.
