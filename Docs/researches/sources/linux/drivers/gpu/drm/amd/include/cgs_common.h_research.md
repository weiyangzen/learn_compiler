# Research: sources/linux/drivers/gpu/drm/amd/include/cgs_common.h

## Purpose

`cgs_common.h` defines the common CGS interface used by AMD GPU components to access registers and firmware information through an opaque device handle. CGS abstracts MMIO, indirect register spaces, and firmware metadata behind an operations table, allowing lower-level code to call uniform helpers without directly knowing the containing driver-private structure.

## Important APIs/Data Structures

- `struct cgs_device` is an opaque base object whose first field is `const struct cgs_ops *ops`; comments state it should be embedded at the start of driver-private structures.
- `enum cgs_ind_reg` names indirect register spaces: PCIe, SMC, UVD context, DIDT, GC CAC, SE CAC, and audio endpoint.
- `enum cgs_ucode_id` names firmware blobs for SMU, SDMA, CP CE/PFP/ME/MEC, MEC jump tables, GMCON RENG, RLC G, storage, and a maximum sentinel.
- `struct cgs_firmware_info` returns firmware version fields, image size, memory-controller address, SMC start address, kernel pointer, and a kicker flag.
- Callback typedefs define the CGS operations: `cgs_read_register_t`, `cgs_write_register_t`, `cgs_read_ind_register_t`, `cgs_write_ind_register_t`, and `cgs_get_firmware_info`.
- `struct cgs_ops` aggregates the MMIO/indirect/firmware callbacks.
- Register field macros include `CGS_REG_FIELD_SHIFT`, `CGS_REG_FIELD_MASK`, `CGS_REG_SET_FIELD`, `CGS_REG_GET_FIELD`, `CGS_WREG32_FIELD`, and `CGS_WREG32_FIELD_IND`.
- Call-through macros `CGS_CALL`, `cgs_read_register`, `cgs_write_register`, `cgs_read_ind_register`, `cgs_write_ind_register`, and `cgs_get_firmware_info` provide function-like access to the ops table.

## Control Flow

The header implements macro-level dispatch rather than functions:

1. A driver-private object embeds or aliases `struct cgs_device` and initializes `ops`.
2. CGS users call a macro such as `cgs_read_register(dev, offset)`.
3. `CGS_CALL` casts `dev` to `struct cgs_device *` and invokes the corresponding callback from `ops`.
4. Field helper macros read-modify-write MMIO or indirect register fields by combining a register base macro, field mask, and shift macro.
5. Firmware users call `cgs_get_firmware_info(dev, type, info)` to populate `struct cgs_firmware_info` for a selected `enum cgs_ucode_id`.

## Dependencies

- Includes `amd_shared.h` for shared AMD driver definitions and basic types such as fixed-width integers and `bool`.
- The field macros depend on register headers that define names like `reg__field__SHIFT`, `reg__field_MASK`, `mmREG`, and `ixREG`.
- `CGS_OS_CALL` assumes an `os_ops` member exists in an OS-specific CGS extension even though only a forward declaration of `struct cgs_os_ops` appears in this header.
- The ops callbacks depend on AMDGPU driver code to provide correct MMIO, indirect-space, and firmware-loading implementations.

## Integration Points

- PowerPlay/SMU and related AMD GPU subsystems can use CGS to avoid direct coupling to AMDGPU device internals.
- Register access integrates with generated AMD register headers through `mm*`, `ix*`, mask, and shift naming conventions.
- Firmware loading integrates with the driver firmware manager through `cgs_get_firmware_info` and `enum cgs_ucode_id`.
- OS-specific CGS layers can extend `struct cgs_device` with `os_ops` while keeping the common register and firmware interface stable.

## Risks

- `CGS_CALL` performs no null checks. A missing `ops` table or callback is an immediate kernel crash.
- The design relies on `struct cgs_device` being at the start of the private object or otherwise safely castable; violating that embedding contract corrupts dispatch.
- `CGS_WREG32_FIELD` and `_IND` perform read-modify-write without locking. Callers must handle register concurrency and side effects.
- Field macros trust generated mask and shift names. A typo or incompatible register header fails at compile time or, worse, writes the wrong bits if names collide.
- The `cgs_handle_t` typedef is an unsigned long and can hide pointer/integer lifetime mistakes if used by consumers elsewhere.

## Test/Build Signals

- Compile coverage should validate callback typedef signatures, macro expansion against included register headers, and the availability of `amd_shared.h` types.
- Runtime smoke tests include reading/writing harmless registers through CGS, reading indirect spaces, and fetching each supported firmware info ID on hardware that provides it.
- Static analysis should focus on null ops pointers, incorrect object embedding, unchecked firmware pointers, and RMW sequences that need locking.
- Firmware load logs and GPU initialization paths are integration signals for `cgs_get_firmware_info`.
