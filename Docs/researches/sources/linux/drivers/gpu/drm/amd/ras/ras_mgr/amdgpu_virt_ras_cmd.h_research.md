# Research: sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_virt_ras_cmd.h

## Purpose

This header defines the VF-side virtual RAS command state and public API. It provides the manager and command dispatcher with declarations for SR-IOV RAS lifecycle, command handling, remote-uniras status, and address translation helpers.

## Important APIs/Data Structures

- `struct remote_batch_trace_mgr` tracks batch-trace snapshot state.
- `struct amdgpu_virt_shared_mem` describes shared command memory.
- `struct vram_blocks_ecc` caches VRAM block ECC data.
- `struct amdgpu_virt_ras_cmd` groups virtual RAS shared-memory and remote-management state.
- Declares lifecycle functions, `amdgpu_virt_ras_handle_cmd()`, reset hooks, `amdgpu_virt_ras_set_remote_uniras()`, `amdgpu_virt_ras_remote_uniras_enabled()`, address validity, and retired-address conversion.

## Control Flow

- The physical manager calls software/hardware init and fini on VF devices.
- Command submission on VFs calls `amdgpu_virt_ras_handle_cmd()` instead of local rascore command handling.
- Reset paths call pre/post hooks to suspend and resume virtual command state.

## Dependencies

- Includes rascore and AMDGPU types through surrounding includes in implementation users.
- Depends on `struct amdgpu_device`, `struct ras_core_context`, and `struct ras_cmd_ctx`.
- The implementation depends on SR-IOV virtualization callbacks and shared-memory transport.

## Integration Points

- Included by `amdgpu_ras_cmd.c` and `amdgpu_ras_mgr.c`.
- Provides the virtualized branch of unified RAS command/lifecycle behavior for SR-IOV VFs.

## Risks

- Struct fields describe transport state shared across lifecycle and reset code; incompatible layout changes require coordinated implementation updates.
- Public helper return values must be interpreted separately from local rascore command results.
- Remote-uniras status is only meaningful when the virtual RAS command context is initialized.

## Test/Build Signals

- Build signal: VF-aware manager and command files compile against these declarations.
- Runtime signal: SR-IOV VF devices initialize virtual RAS state and preserve command functionality across reset.
