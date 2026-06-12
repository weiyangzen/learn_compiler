# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_0_sh_mask.h

## Purpose

This generated AMDGPU register header defines bitfield shift and mask macros for SDMA1 4.0 registers in the `sdma1_sdma1dec` block. It supplies the field-level metadata needed to build, modify, and decode register values whose addresses are defined in `sdma1_4_0_offset.h`.

The file contains no executable logic. Its role is to keep bit positions out of driver code and make register programming readable and consistent.

## Important APIs/Data Structures

- Include guard: `_sdma1_4_0_SH_MASK_HEADER`.
- Shift macros: `SDMA1_<REGISTER>__<FIELD>__SHIFT`, such as `SDMA1_VM_CTX_CNTL__VMID__SHIFT`.
- Mask macros: `SDMA1_<REGISTER>__<FIELD>_MASK`, such as `SDMA1_VM_CTX_CNTL__VMID_MASK`.
- Common engine fields: microcode address/data, VM control/context, active function ID, virtual reset, VF enable, context/public register classification, MMHUB control, power/clock/control, status, EDC, atomic, UTCL1, physical address, error, performance, trust, and IOV-related fields.
- Queue context fields: repeated GFX, PAGE, RLC0, and RLC1 fields for ring-buffer control, ring base pointers, read/write pointers, polling, indirect buffers, context status/control, doorbells, preemption, AQL, minor pointer update, and mid-command state.
- Access-classification fields: `SDMA1_CONTEXT_REG_TYPE*__...` and `SDMA1_PUB_REG_TYPE*__...` encode which registers are context or public registers.

## Control Flow

There is no runtime control flow. Consumers use the macros in preprocessor-expanded bit operations:

- extract a field by masking and shifting a register value,
- compose a field value by shifting into position and applying the mask,
- clear and set fields during read-modify-write register programming.

The file layout mirrors the hardware register list. Each `//SDMA1_*` comment introduces a register, followed by that register's shift macros and mask macros. For compound classification registers, a single register has many one-bit fields identifying other registers.

## Dependencies

This header has no direct includes. It depends conceptually on the SDMA1 4.0 hardware register specification and is intended to be used with:

- `sdma1_4_0_offset.h` for register locations.
- `sdma1_4_0_default.h` for reset/default values.
- AMDGPU bitfield helper macros or conventional C bit operations in consuming code.

Field names are tied to SDMA1 4.0. Another hardware generation can reuse register names but alter masks, shifts, or available fields.

## Integration Points

The header integrates with register programming paths that configure SDMA1 virtualization, VM context, ring buffers, indirect buffers, doorbells, polling, preemption, power, clock, UTCL1, atomic, EDC, and performance behavior.

The VM and virtualization fields integrate with SR-IOV and VMID selection: `ACTIVE_FCN_ID`, `VM_CTX_CNTL`, `VIRT_RESET_REQ`, and `VF_ENABLE` define bit layouts for VF/PF control and VM context attribution.

The queue-context fields integrate with SDMA ring management. They let driver code set queue enablement, ring size, base-address alignment, read/write pointer widths, polling addresses, IB parameters, doorbell enable/offset, context status, and mid-command save/restore fields without hard-coded bit positions.

## Risks

- Masks use an `L` suffix and are raw C integer constants. Consumers must avoid sign-extension or width assumptions when combining them with 64-bit arithmetic.
- Shifts and masks are valid only for SDMA1 4.0. Using them with `sdma1_4_2_2_offset.h` or another generation may decode the wrong fields.
- Some masks cover reserved fields. Writing reserved bits directly can violate hardware requirements; consumers should preserve reserved bits unless the hardware spec says otherwise.
- Queue field patterns repeat heavily, increasing the chance of using a GFX mask for PAGE or RLC state in driver code.
- Field macros do not enforce value range. Callers must ensure shifted values fit the corresponding mask.

## Test/Build Signals

- Build signal: C files using these names should compile against the generated AMDGPU headers for SDMA1 4.0.
- Static signal: every bitfield macro expected by SDMA1 4.0 register programming code should exist and match the paired offset header naming.
- Runtime signal: read-modify-write operations should preserve reserved bits, program queue registers correctly, and decode status/error/IOV fields as expected during SDMA initialization and diagnostics.
- Useful validation comes from hardware register dumps, GPU ring tests, VM/SR-IOV tests, suspend/resume, and SDMA error-injection diagnostics rather than standalone unit tests.
