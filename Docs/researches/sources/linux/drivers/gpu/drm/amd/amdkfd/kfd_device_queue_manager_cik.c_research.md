# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_cik.c

## Purpose

This file provides CIK/GFX7-specific DQM ASIC hooks. It defines how KFD programs SH_MEM aperture/cache policy fields, derives 64-bit flat-memory base encodings, initializes SDMA VM address fields, and selects the CIK MQD manager.

## Important APIs/Data Structures

- `device_queue_manager_init_cik` populates `struct device_queue_manager_asic_ops` with CIK callbacks.
- `set_cache_memory_policy_cik` validates and programs default and alternate aperture memory types for QPD SH_MEM state.
- `compute_sh_mem_bases_64bit` encodes the top address nybble into CIK `PRIVATE_BASE` and `SHARED_BASE` fields.
- `init_sdma_vm` sets `q->properties.sdma_vm_addr` using the process LDS/GPUVM nybble.
- `APE1_FIXED_BITS_MASK` and `APE1_LIMIT_ALIGNMENT` describe CIK's 64K-aligned alternate aperture encoding constraints.

## Control Flow

- Shared DQM initialization calls `device_queue_manager_init_cik` for Kaveri and Hawaii devices.
- Cache policy setup disables APE1 when the alternate aperture size is zero, otherwise validates that base and limit can be represented by the hardware's sign-extended 64K-aligned register format.
- The callback maps coherent policy to noncached MTYPE and noncoherent policy to cached MTYPE, then stores SH_MEM config, APE1 base/limit, and SH_MEM bases in the QPD.
- SDMA VM setup derives the SDMA virtual address shared-base bits from the same high-address nybble used for flat memory.
- `update_qpd_cik` is intentionally a no-op because all required QPD generation-specific state is set through cache policy and aperture initialization.

## Dependencies

- Depends on `kfd_device_queue_manager.h`, CIK register definitions, OSS 2.4 masks, and GFX 7.2 masks.
- Uses `mqd_manager_init_cik`, implemented outside this file, to create the generation-specific MQD manager.
- Relies on `qpd_to_pdd` and `get_sh_mem_bases_nybble_64` from shared KFD data structures and helpers.

## Integration Points

- Shared DQM calls `set_cache_memory_policy_cik` through `dqm->asic_ops.set_cache_memory_policy` when userspace configures memory policy.
- Queue creation calls `init_sdma_vm` for SDMA queues so their MQDs contain the right generation-specific VM address value.
- `program_sh_mem_settings` in the shared DQM later writes the QPD fields produced here to hardware for the assigned VMID.
- The MQD manager selected here handles CIK MQD allocation, initialization, loading, destruction, and debug operations.

## Risks

- APE1 validation is strict. Incorrect masking could allow kernel/non-user addresses or reject valid user apertures.
- CIK encodes only top address bits for LDS/scratch/GPUVM, so assumptions about flat-memory aperture placement must match `kfd_flat_memory.c`.
- Cache MTYPE choices differ from newer generations; copying newer policy logic into this file would misprogram CIK.
- SDMA VM address programming is required on this generation, unlike SDMAv4+ generations where it is zero.

## Test/Build Signals

- Build signal: this file is relevant when CIK KFD support is enabled and must resolve CIK register/mask macros and `mqd_manager_init_cik`.
- Runtime signal: creating CIK compute and SDMA queues should program SH_MEM and SDMA VM fields without APE1 validation failures.
- Memory-policy tests should cover disabled APE1, valid 64K-aligned APE1, and rejected base/limit combinations.
