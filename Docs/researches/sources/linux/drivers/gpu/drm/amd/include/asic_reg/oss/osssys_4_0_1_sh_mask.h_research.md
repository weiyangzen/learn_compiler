# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/oss/osssys_4_0_1_sh_mask.h

## Purpose

`osssys_4_0_1_sh_mask.h` is a generated AMDGPU register-field definition header for the OSSSYS 4.0.1 block. It does not implement executable logic. Instead, it gives C preprocessor constants for bit positions and masks used to pack, unpack, update, and inspect fields in OSS interrupt-handler (IH) and semaphore (SEM) registers.

The header complements an offset header such as `osssys_4_0_offset.h`: offset macros identify which memory-mapped register to access, while this file identifies which bits inside that register have meaning. The file is protected by `_osssys_4_0_1_SH_MASK_HEADER` and is intended for direct inclusion by low-level AMD GPU driver code that programs the OSS interrupt rings, virtualization controls, mailbox/semaphore behavior, credit handling, flood/drop handling, and diagnostics.

## Important APIs and Data Structures

The public surface is entirely macro based. For each hardware register field, the file generally defines:

- `<REGISTER>__<FIELD>__SHIFT`: the low bit position of the field.
- `<REGISTER>__<FIELD>_MASK`: the register-width mask for the field after shifting.

Important field groups include:

- `IH_VMID_0_LUT` through `IH_VMID_15_LUT` and `_MM` variants: PASID lookup table fields for interrupt VMID mapping.
- `IH_COOKIE_0` through `IH_COOKIE_7`: interrupt vector cookie layout, including client ID, source ID, ring ID, VM ID, timestamp segments, PASID source, and 128-bit context ID segments.
- `IH_RB_CNTL`, `IH_RB_BASE`, `IH_RB_RPTR`, `IH_RB_WPTR`, and ring1/ring2 variants: interrupt ring buffer enablement, size, writeback, overflow, pointer, memory-controller, VMID, and doorbell-read-pointer fields.
- `IH_VERSION`, `IH_CNTL`, `IH_CNTL2`, and `IH_STATUS`: version reporting, write-pointer update timing, FIFO/high-water settings, idle/full/overflow/stall status, and self-interrupt state.
- `IH_PERFMON_CNTL` and `IH_PERFCOUNTER*_RESULT`: IH performance counter selection, enable, clear, and result fields.
- `IH_DSM_MATCH_*` and `IH_DSM_MATCH_FCN_ID`: dynamic stall/match filter controls over source, function ID, timestamp, ring ID, VMID, PASID, client ID, and match data.
- `IH_LIMIT_INT_RATE_CNTL`, `IH_INT_FLOOD_*`, `IH_STORM_CLIENT_LIST_CNTL`, and `IH_INT_DROP_*`: interrupt rate limiting, flood status, storm-client selection, and programmable interrupt drop matching.
- `IH_INT_FLAGS`, `IH_LAST_INT_INFO*`, `IH_CLIENT_CREDIT_ERROR`, `IH_CREDIT_STATUS`, `IH_GPU_IOV_VIOLATION_LOG`, `IH_COOKIE_REC_VIOLATION_LOG`, and `IH_MMHUB_ERROR`: interrupt source flags, last interrupt capture, credit errors, virtualization violation logging, cookie-recorder violation logging, and MMHUB write-response errors.
- `SEM_CLK_CTRL`, `SEM_UTC_*`, `SEM_MCIF_CONFIG`, `SEM_STATUS`, `SEM_MAILBOX*`, `SEM_CHICKEN_BITS*`, `SEM_RESP_*`, `SEM_ATOMIC_OP_LUT`, `SEM_EDC_CONFIG`, and `SEM_MMHUB_CNTL`: semaphore clocking, UTC/UTCL2 behavior, memory-interface credits, status, mailbox routing, feature toggles, response-address tables, atomic operation mapping, EDC disable, and MMHUB settings.
- `IH_ACTIVE_FCN_ID`, `IH_VIRT_RESET_REQ`, `SEM_ACTIVE_FCN_ID`, and `SEM_VIRT_RESET_REQ`: PF/VF active function and virtual reset request fields.
- `IH_CID_REMAP_*` and `SEM_CID_REMAP_*`: client-ID and initiator-ID remapping tables.

There are no C structs, enums, functions, or inline helpers in this file. The macro names themselves are the API contract.

## Control Flow

There is no runtime control flow. The only compile-time control flow is the include guard. In normal driver use, consuming code reads a register value through an MMIO helper, isolates a field using the `_MASK` macro, right-shifts by the matching `__SHIFT`, or creates a value by left-shifting field input and masking it before writing the register.

The field definitions imply operational flows in the consuming driver:

- Initialize IH rings by programming ring base, high address, size, pointer, writeback, MC, VMID, and enable fields.
- Service interrupt rings by reading pointer/status fields and checking overflow/flood bits.
- Configure virtualization by setting active function IDs, VF/PF reset bits, VF ring status handling, and IOV violation log interpretation.
- Configure SEM/UTCL2/mailbox behavior by writing client routing, mailbox enable, outstanding thresholds, and response table addresses.
- Diagnose hardware behavior by reading status, last interrupt info, credit status, MMHUB errors, and violation logs.

## Dependencies

This header has no `#include` dependencies. It depends on the AMDGPU register naming convention and on external code that pairs these field constants with the correct register offsets. The most direct companion in this work item is `osssys_4_0_offset.h`, whose `mm...` macros identify the registers corresponding to most field groups in this file.

The values are hardware contract data, not derived from local algorithms. They are therefore coupled to the OSSSYS 4.0.1 ASIC register specification and to other generated ASIC headers in `drivers/gpu/drm/amd/include/asic_reg/oss/`.

## Integration Points

The header integrates with low-level AMDGPU code that performs MMIO register access against OSSSYS. Typical integration looks like:

- Include the offset header and this shift/mask header for an ASIC generation.
- Use `mmIH_*` or `mmSEM_*` offset macros to select a register.
- Use `*_MASK` and `*__SHIFT` macros to compose field values or decode readback values.
- Feed the composed register values into AMDGPU register helpers such as read-modify-write wrappers, direct register writes, interrupt initialization routines, virtualization paths, and debug/status collection paths.

Key integration areas are IH ring setup and teardown, interrupt processing, SR-IOV/PF/VF handling, interrupt storm mitigation, mailbox/semaphore routing for client blocks such as SDMA/UVD/VCE/GC, and diagnostics exposed through driver logging or debug tooling.

## Risks

The largest risk is semantic drift from the hardware specification. A wrong mask or shift can silently program a neighboring field, decode status incorrectly, or corrupt interrupt/semaphore setup.

Other risks include:

- Mismatching this 4.0.1 field header with an incompatible offset header or ASIC version.
- Treating reserved masks as writable configuration rather than preserving hardware-defined reserved bits.
- Confusing repeated ring0/ring1/ring2 fields, especially where ring0 has writeback address fields not mirrored in the same way by the later rings.
- Misusing `L`-suffixed constants in contexts that require exact unsigned width; consumers should use appropriate casts or register helper conventions when composing 32-bit values.
- Assuming all field groups in this file have matching offsets in the 4.0 offset header. The mask file includes 4.0.1-specific groups such as `IH_INT_DROP_*` that are not present in the listed 4.0 offset file.
- Updating generated headers manually instead of regenerating them from the authoritative register database.

## Test and Build Signals

This header is compile-time data. Useful validation signals are:

- A kernel or AMDGPU build that includes this ASIC header succeeds without duplicate macro or include-guard conflicts.
- Register programming code compiles after including both the offset and shift/mask headers.
- Runtime smoke tests on matching AMD hardware can initialize IH rings, receive interrupts, avoid unexpected ring overflow, and read stable `IH_STATUS`/`SEM_STATUS` values.
- SR-IOV or virtualization tests can exercise active function IDs, reset requests, VF ring status, and IOV violation logs.
- Static checks can compare masks and shifts against generated register specifications, ensuring each mask aligns with its shift and intended field width.

