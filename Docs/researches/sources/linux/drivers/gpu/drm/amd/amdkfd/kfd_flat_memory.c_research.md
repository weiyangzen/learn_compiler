# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_flat_memory.c

## Purpose

This file assigns per-process, per-device flat-memory apertures for LDS, scratch/private memory, GPUVM/SVM, CWSR trap state, and kernel IB reservations. It provides the address-layout data later consumed by DQM SH_MEM programming and queue setup.

## Important APIs/Data Structures

- `kfd_init_apertures` iterates accessible KFD devices and initializes each process-device aperture set.
- `kfd_init_apertures_vi`, `kfd_init_apertures_v9`, and `kfd_init_apertures_v12` encode generation-specific LDS, scratch, GPUVM, CWSR, and IB placement.
- Macros such as `MAKE_GPUVM_APP_BASE_VI`, `MAKE_SCRATCH_APP_BASE_VI`, `MAKE_LDS_APP_BASE_VI`, `MAKE_LDS_APP_BASE_V9`, and `MAKE_SCRATCH_APP_BASE_V9` define generation-specific aperture bases and limits.
- `SVM_USER_BASE`, `SVM_CWSR_BASE`, and `SVM_IB_BASE` reserve low SVM VA space for KFD kernel uses before user-managed SVM.
- Important outputs are `pdd->lds_base/limit`, `pdd->gpuvm_base/limit`, `pdd->scratch_base/limit`, and `pdd->qpd.cwsr_base/ib_base`.

## Control Flow

- `kfd_init_apertures` enumerates topology devices, skips unavailable or cgroup-denied devices, creates process-device data, and assigns apertures based on process bitness and GPU generation.
- For 32-bit user mode, all aperture fields are set to zero because KFD does not support these apertures for 32-bit processes.
- VI-era devices place LDS and scratch in fixed high-address regions and expose GPUVM from the reserved bottom or SVM user base to the device GPUVM size.
- GFX9 devices use high 16-bit aperture bases for LDS and scratch, expose GPUVM above `AMDGPU_VA_RESERVED_BOTTOM`, and place CWSR on the opposite side of the VM hole.
- GFX12.1 and newer path in this file uses amdgpu GMC shared/private aperture values for LDS and scratch while keeping the GFX9-style GPUVM and CWSR layout.

## Dependencies

- Depends on KFD topology enumeration, cgroup permission checks, process-device data creation, and KFD private structures.
- Uses amdgpu VM constants such as `AMDGPU_VA_RESERVED_BOTTOM` and `AMDGPU_VA_RESERVED_TRAP_START`.
- Consumes device shared resources, especially `gpuvm_size`, and amdgpu GMC shared/private aperture fields for newer hardware.
- The DQM generation-specific files depend on these aperture values when computing SH_MEM base register values.

## Integration Points

- Called during process setup so each process has aperture data before queue registration and SH_MEM programming.
- `kfd_device_queue_manager_*` files convert `pdd->lds_base` and `pdd->scratch_base` into hardware SH_MEM base fields.
- QPD CWSR and IB base values are used by queue and trap-handler setup for context save/restore and kernel indirect buffers.
- Userspace sees these aperture ranges through process/device properties and relies on them for valid flat-memory pointer placement.

## Risks

- The address-layout comments describe strict hardware behavior for ATC/GPUVM conversion and aperture overlap. Bad base/limit placement can cause memory violations or wrong translation paths.
- 32-bit processes receive zero apertures, so callers must not assume nonzero LDS/scratch/GPUVM ranges.
- VI, GFX9, and GFX12 have different aperture encodings; routing a device to the wrong helper causes DQM SH_MEM programming to be wrong.
- SVM low-space reservations for CWSR and IB must stay aligned with `KFD_CWSR_TBA_TMA_SIZE`, page size, and user SVM expectations.
- The GFX12 helper is selected for GFX12.1+ in this file, so it must match the v12.1 DQM base encoding assumptions.

## Test/Build Signals

- Build signal: amdgpu VM constants, KFD topology helpers, and process-device allocation APIs must be available.
- Runtime signal: process creation should produce valid nonzero aperture ranges for 64-bit processes on each accessible GPU and zero ranges for 32-bit processes.
- Queue execution tests should verify DQM SH_MEM programming derived from these apertures works for VI, GFX9, and GFX12.1+ devices.
- SVM and CWSR tests should confirm reserved low SVM areas and trap locations do not collide with user allocations.
