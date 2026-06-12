# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/oss/osssys_4_0_sh_mask.h

## Purpose

`osssys_4_0_sh_mask.h` is a generated AMDGPU OSSSYS register field definition header for the `osssys_osssysdec` address block. It does not implement runtime behavior; it supplies C preprocessor constants that describe bit shifts and masks for OSS interrupt handler (`IH`) and semaphore/SEM registers in the OSSSYS 4.0 register layout.

The header is paired conceptually with offset headers that name register addresses. Driver code can combine an offset macro such as an `mmIH_*` register address from a matching offset header with this file's `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` macros to construct register values, extract status fields, and avoid hard-coded bit positions in ASIC-specific code.

## Important APIs/Data Structures

This file exposes only macros. The naming convention is the central API:

- `<REGISTER>__<FIELD>__SHIFT` gives the low bit of a field within a 32-bit register.
- `<REGISTER>__<FIELD>_MASK` gives the field mask in its in-register position.
- Reserved and `REGISTER_LAST_PART*` entries document unused or boundary registers in the generated block.

Important register families represented here include:

- `IH_VMID_0_LUT` through `IH_VMID_15_LUT` and matching `_MM` variants, each defining a 16-bit `PASID` field.
- `IH_COOKIE_0` through `IH_COOKIE_7`, which describe interrupt cookie fields such as client ID, source ID, ring ID, VM ID, timestamp fragments, PASID source, and context ID fragments.
- `IH_RB_*`, `IH_RB_*_RING1`, and `IH_RB_*_RING2`, which define ring buffer enablement, size, writeback, overflow, read/write pointer, base address, and doorbell pointer fields.
- `IH_CNTL`, `IH_CNTL2`, `IH_STATUS`, `IH_INT_FLAGS`, `IH_LIMIT_INT_RATE_CNTL`, and flood/status registers, which describe interrupt handling behavior, status reporting, rate limiting, and storm/flood diagnostics.
- `IH_DSM_MATCH_*`, `IH_CLIENT_CFG*`, and `IH_CID_REMAP_*`, which define matching, client configuration, and client ID remapping fields.
- `IH_ACTIVE_FCN_ID`, `IH_VIRT_RESET_REQ`, `IH_GPU_IOV_VIOLATION_LOG`, and related virtualization fields for PF/VF selection, reset request state, and violation logging.
- `SEM_*` registers for UTC/UTCL2 configuration, MCIF configuration, mailbox client routing, mailbox control, SEM status, SEM performance counters, SEM GPU IOV logging, response addresses, SEM client remapping, atomic operation LUTs, EDC configuration, and SEM MMHUB control.

There are no C structs, functions, enums, or inline helpers in this header. The register schema itself is encoded in macro names and numeric constants.

## Control Flow

The header has no executable control flow. Its only compile-time control is the include guard `_osssys_4_0_SH_MASK_HEADER`.

Runtime control flow appears in consumers, not in this file. A typical driver path would:

1. Include an OSSSYS offset header and this shift/mask header.
2. Read or prepare a 32-bit register value.
3. Clear a field with the `_MASK` macro.
4. Insert a new field value shifted by the matching `__SHIFT` macro.
5. Write the value back through the AMDGPU register access layer, or decode a read value by masking and shifting.

The field groupings imply several hardware flows even though they are not implemented here: IH ring setup, interrupt write pointer update/writeback, interrupt cookie decoding, interrupt storm/flood handling, SR-IOV PF/VF identification, SEM mailbox routing, and SEM response address programming.

## Dependencies

This header is self-contained. It includes no other headers and depends only on the C preprocessor. The values are AMD hardware interface constants and must match the corresponding ASIC register specification.

Practical consumers depend on compatible register offset definitions from the same OSSSYS generation or a deliberately compatible generation. Because this file provides masks but not addresses, it is normally used beside an `*_offset.h` header and common AMDGPU register helpers that perform MMIO or indirect register access.

## Integration Points

Integration points are the AMDGPU ASIC-specific paths that configure or inspect OSS interrupt and SEM hardware:

- Interrupt handler setup can use `IH_RB_CNTL`, `IH_RB_BASE`, `IH_RB_BASE_HI`, `IH_RB_RPTR`, `IH_RB_WPTR`, and doorbell fields to initialize and service IH rings.
- Interrupt event parsing can use `IH_COOKIE_*` field masks to decode cookie words emitted by hardware.
- Virtualization and SR-IOV code can use `IH_ACTIVE_FCN_ID`, `IH_VIRT_RESET_REQ`, `IH_VF_RB*`, `SEM_ACTIVE_FCN_ID`, and `SEM_VIRT_RESET_REQ` masks to select or diagnose PF/VF behavior.
- Reliability and diagnostics paths can use flood, credit, violation, retry, status, scratch, and last-interrupt registers to report hardware state.
- SEM/UTC and mailbox code can use `SEM_UTC_*`, `SEM_MAILBOX*`, `SEM_RESP_*`, `SEM_CID_REMAP_*`, and `SEM_ATOMIC_OP_LUT` fields to configure request routing and response behavior.

The file's macro names must line up with register names from the selected offset header. If a register exists in an offset header but has no matching mask definitions here, consumers must not assume field compatibility without checking the target ASIC generation.

## Risks

- Incorrect mask or shift constants directly affect hardware programming and can corrupt unrelated fields in the same register.
- Mixing this 4.0 mask header with an incompatible offset header can silently compile while producing wrong MMIO programming.
- Many fields are reserved. Writing nonzero values to reserved bits may produce undefined hardware behavior, so consumers should preserve or explicitly clear them according to hardware guidance.
- Pointer and address fields use shifted or truncated masks, such as read/write pointer offsets and address-low fields. Consumers must respect required alignment and address splitting.
- Ring buffer overflow and interrupt flood/status fields include clear/status bits; read-modify-write code must distinguish write-one-to-clear fields from ordinary configuration fields.
- The generated macro surface is large and repetitive, making copy/paste mistakes easy when selecting ring 0, ring 1, ring 2, MM, PF/VF, or SEM variants.

## Test/Build Signals

Because this is a macro-only header, useful validation is mostly build-time and integration-oriented:

- A kernel or AMDGPU subset build that includes OSSSYS 4.0 consumers should compile without undefined macro errors.
- Preprocessor-level or compile-time checks can verify that expected registers have both `__SHIFT` and `_MASK` definitions and that masks align with their shifts.
- Driver tests or hardware bring-up should confirm IH ring initialization, interrupt delivery, write pointer updates, overflow handling, and interrupt cookie decoding.
- SR-IOV or virtualization tests should exercise PF/VF function ID, reset request, and violation log fields where supported.
- SEM mailbox, response, UTC, and client remap paths should be validated on hardware or simulator configurations that expose the OSSSYS 4.0 register block.
