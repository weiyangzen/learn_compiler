# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_umr.h

## Purpose

`amdgpu_umr.h` defines debugfs ioctl payloads and state containers used by AMDGPU register and GPR/wavefront inspection tooling. It is a compact UMR-facing ABI header for selecting GRBM/SRBM register-bank state and GPR or wave read context.

## Important APIs/Data Structures

- `struct amdgpu_debugfs_regs2_iocdata` is the original register-selection ioctl payload. It selects SRBM state, GRBM state, and power-gating lock behavior.
- `struct amdgpu_debugfs_regs2_iocdata_v2` extends the original payload with `xcc_id` for multi-XCC devices.
- `struct amdgpu_debugfs_gprwave_iocdata` selects GPR or wave access coordinates: shader engine, shader array, CU, wave, SIMD, XCC, thread, and VGPR/SGPR selector.
- `struct amdgpu_debugfs_regs2_data` and `struct amdgpu_debugfs_gprwave_data` are per-open debugfs state objects containing `adev`, a mutex, and the selected ioctl state.
- `enum AMDGPU_DEBUGFS_REGS2_CMDS` and `enum AMDGPU_DEBUGFS_GPRWAVE_CMDS` define ioctl command numbers.
- `AMDGPU_DEBUGFS_REGS2_IOC_SET_STATE`, `AMDGPU_DEBUGFS_REGS2_IOC_SET_STATE_V2`, and `AMDGPU_DEBUGFS_GPRWAVE_IOC_SET_STATE` build `_IOWR` ioctl numbers.

## Control Flow

Debugfs register or GPR/wave files allocate one of the per-file state structures and use these ioctl payloads to update selector state under the embedded mutex. Subsequent read/write operations in the implementation files use the stored GRBM/SRBM/XCC or wave/GPR selector to address the requested hardware context.

## Dependencies

- Linux ioctl encoding from `<linux/ioctl.h>`.
- AMDGPU debugfs implementation files consume these declarations together with `struct amdgpu_device`.
- Userspace UMR/debug tools must match the struct layouts and ioctl numbers defined here.

## Integration Points

- Register debugfs files expose context selection through the regs2 ioctls.
- GPR/wave debugfs files expose wavefront and register-bank selection through the GPRWAVE ioctl.
- Multi-XCC support integrates through the v2 register ioctl and `xcc_id` in the GPR/wave selector.
- Tooling such as UMR depends on these structures as the userspace/kernel contract.

## Risks

- This is ioctl ABI. Reordering fields, changing widths, or reusing command numbers would break existing debug tools.
- The original regs2 payload has no `xcc_id`; implementations must handle v1 and v2 state correctly.
- Selector values are hardware coordinates. Implementation users must validate ranges before programming GRBM/SRBM or reading wave/GPR state.
- The ioctl type value `0x20` and command IDs must remain unique relative to the associated debugfs file handlers.

## Test/Build Signals

- Build signal: debugfs implementations should compile with both v1 and v2 register ioctl payloads.
- Runtime signal: UMR-style tooling can set register state, then read registers from the selected GRBM/SRBM/XCC context.
- GPR/wave signal: valid selector ioctls followed by reads should return data for the requested wave or GPR bank; invalid selectors should fail in the implementation layer.
