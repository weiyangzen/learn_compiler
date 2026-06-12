# Research: sources/linux/drivers/gpu/drm/amd/include/amdgpu_reg_state.h

## Purpose

This header defines AMDGPU register-state dump formats and sysfs integration declarations. It provides typed binary layouts for collecting XGMI, WAFL, PCIe, and user-defined SMN register snapshots, plus helper macros that call ASIC-specific register-state providers.

## Important APIs/Data Structures

- `enum amdgpu_reg_state` identifies dump types: invalid, XGMI, WAFL, PCIe, USR, and USR_1.
- `enum amdgpu_sysfs_reg_offset` assigns fixed sysfs address windows for each state type, from `0x0000` through `0x5000`.
- `struct amdgpu_reg_state_header` stores common dump metadata: structure size, format/content revisions, state type, instance count, and padding.
- `enum amdgpu_reg_inst_state` records per-instance status: OK, disabled, or access error.
- `struct amdgpu_smn_reg_data` stores one SMN register address/value pair.
- State-specific containers use flexible arrays: `amdgpu_regs_xgmi_v1_0`, `amdgpu_regs_wafl_v1_0`, `amdgpu_regs_pcie_v1_0`, `amdgpu_regs_usr_v1_0`, and their top-level `amdgpu_reg_state_*_v1_0` wrappers.
- `amdgpu_reginst_size()` computes aggregate instance payload size, while `amdgpu_asic_get_reg_state_supported()` and `amdgpu_asic_get_reg_state()` dispatch through `adev->asic_funcs`.

## Control Flow

- There is no full implementation flow in this header.
- Sysfs initialization/finalization are declared as `amdgpu_reg_state_sysfs_init()` and `amdgpu_reg_state_sysfs_fini()`.
- A sysfs read path can determine whether the ASIC supports register-state dumping, call the ASIC hook through `amdgpu_asic_get_reg_state()`, and fill one of the versioned binary formats.
- Per-instance flexible arrays let producers append a variable number of SMN registers after each instance header or PCIe fixed fields.

## Dependencies

- Requires fixed-width integer and `size_t` types from the surrounding kernel include context.
- References `struct amdgpu_device` and its `asic_funcs->get_reg_state` callback without defining them here.
- The sysfs implementation and ASIC-specific callback implementations live outside this header.

## Integration Points

- AMDGPU sysfs code uses the declared init/fini functions to expose register-state files.
- ASIC function tables integrate by implementing `get_reg_state(adev, state, buf, size)`.
- RAS, diagnostics, and support tooling can consume the binary layouts to inspect interconnect, fabric, PCIe, or user-selected SMN register state.
- PCIe register-state dumps combine PCI config status fields with SMN register snapshots in `amdgpu_regs_pcie_v1_0`.

## Risks

- Flexible-array binary formats require careful size calculations; using a single `num_regs` for all instances in `amdgpu_reginst_size()` is only correct when each instance has the same register count.
- Macros dereference `adev->asic_funcs`; callers must ensure `adev` and `asic_funcs` are valid.
- `amdgpu_asic_get_reg_state()` returns `0` when no callback exists, which can be ambiguous with a successful zero-length operation unless callers check support separately.
- The sysfs offset enum is a user/tooling contract; changing offsets can break consumers.

## Test/Build Signals

- Build signal: files including this header must have visibility for `struct amdgpu_device` where the macros are used.
- Unit signal: generated dump sizes should equal the common header plus the sum of variable instance payloads.
- Runtime signal: supported ASICs should expose sysfs register-state data with matching `state_type`, instance count, and per-instance status.
- Failure signal: short reads, mismatched structure sizes, or instance data extending beyond the provided buffer indicate producer size bugs.
