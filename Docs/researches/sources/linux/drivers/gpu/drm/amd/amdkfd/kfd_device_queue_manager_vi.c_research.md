# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_vi.c

## Purpose

This file provides VI/GFX8-specific DQM ASIC hooks. It validates and programs flat-memory cache policy and APE1 fields, computes SH_MEM bases for 64-bit GPUVM-style apertures, initializes SDMA VM address fields, and selects the VI MQD manager.

## Important APIs/Data Structures

- `device_queue_manager_init_vi` installs VI callbacks in `struct device_queue_manager_asic_ops`.
- `set_cache_memory_policy_vi` configures SH_MEM alignment, default MTYPE, APE1 MTYPE, APE1 base/limit, and SH_MEM base fields.
- `compute_sh_mem_bases_64bit` encodes the top address nybble into GFX8 SH_MEM base fields.
- `init_sdma_vm` computes `q->properties.sdma_vm_addr` from the shared-base nybble for SDMA MQDs.
- `APE1_FIXED_BITS_MASK` and `APE1_LIMIT_ALIGNMENT` enforce hardware representability and user-mode address restrictions.

## Control Flow

- Shared DQM chooses this file for Carrizo, Tonga, Fiji, Polaris, and Vega M style ASICs.
- Cache policy setup disables APE1 when the alternate aperture size is zero or validates base/limit formatting when nonzero.
- Policy mapping chooses `MTYPE_UC` for coherent and `MTYPE_NC` for noncoherent accesses, stores the corresponding SH_MEM fields, and computes bases from process aperture state.
- SDMA VM initialization runs during SDMA queue creation and supplies the generation-specific shared-base value.
- `update_qpd_vi` does not alter QPD state beyond what cache policy setup already handles.

## Dependencies

- Includes GFX8 enum, GFX8 SH masks, OSS 3.0 masks, and the shared DQM header.
- Depends on `qpd_to_pdd`, `get_sh_mem_bases_nybble_64`, and aperture data created by `kfd_flat_memory.c`.
- Uses the VI MQD manager through `mqd_manager_init_vi`.

## Integration Points

- Shared cache policy calls flow into `set_cache_memory_policy_vi` and later hardware programming consumes QPD fields through `program_sh_mem_settings`.
- Queue creation calls `init_sdma_vm` for SDMA queues, tying the generated value to MQD initialization.
- The VI MQD manager selected here is used by all shared DQM queue lifecycle paths on VI hardware.

## Risks

- APE1 address validation is easy to break because the base and inclusive limit have different fixed-bit requirements.
- Cache MTYPE constants differ from CIK even though the control flow is similar.
- SDMA VM address programming is still needed for this generation; using newer zero-SDMA behavior would break SDMA queues.
- The high-address nybble must be nonzero, even, and within supported range, matching aperture allocation assumptions outside this file.

## Test/Build Signals

- Build signal: VI register masks and `mqd_manager_init_vi` must resolve.
- Runtime signal: VI compute and SDMA queues should program SH_MEM and SDMA VM fields consistently.
- Memory policy tests should include coherent and noncoherent defaults, APE1 disabled, valid APE1, and invalid APE1 rejection.
