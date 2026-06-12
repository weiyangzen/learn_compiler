# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_vf_error.c

## Purpose
`amdgpu_vf_error.c` implements a small SR-IOV VF error buffering and transmission path. It records VF-side errors in a circular buffer and later sends them to the PF/GIM side through the virtualization mailbox operation.

## Important APIs/Data Structures
- `amdgpu_vf_error_put` records a VF error code, flags, and 64-bit data payload into `adev->virt.vf_errors`.
- `amdgpu_vf_error_trans_all` drains pending records and sends each through `adev->virt.ops->trans_msg`.
- The code uses `AMDGIM_ERROR_CODE` and `AMDGIM_ERROR_CODE_FLAGS_TO_MAILBOX` macros from the header to pack category/subcode and flags.
- Storage is `struct amdgpu_vf_error_buffer` from `amdgpu_virt.h`, which contains a mutex, read/write counters, and fixed arrays.

## Control Flow
`amdgpu_vf_error_put` first verifies the device is an SR-IOV VF, then computes a VF-category error code, locks the buffer, writes into `write_count % AMDGPU_VF_ERROR_ENTRY_SIZE`, and increments `write_count`. `amdgpu_vf_error_trans_all` validates VF and mailbox operation availability, clamps `read_count` if the ring buffer overran, then sends all unread entries as three mailbox data words.

## Dependencies
The implementation depends on `amdgpu.h`, `amdgpu_vf_error.h`, `mxgpu_ai.h`, SR-IOV state macros, `adev->virt.ops->trans_msg`, and mutex-protected VF error storage in `struct amdgpu_virt`.

## Integration Points
The file integrates with virtualization mailbox messaging through `IDH_LOG_VF_ERROR`. Other driver paths can call `amdgpu_vf_error_put` when VF initialization or runtime failures need to be reported to the host. `amdgpu_vf_error_trans_all` is the flush point for pending errors.

## Risks
The fixed buffer holds only 16 entries; older errors are dropped by advancing `read_count` when producers outpace transmission. Transmission occurs while holding the error mutex, so a slow or reentrant `trans_msg` implementation would be problematic. Non-VF devices silently ignore error puts.

## Test/Build Signals
Build signals include availability of `IDH_LOG_VF_ERROR`, virtualization ops, and VF error buffer fields. Runtime signals include correct mailbox packets for recorded errors, proper overrun handling, and no action on bare-metal or PF devices.
