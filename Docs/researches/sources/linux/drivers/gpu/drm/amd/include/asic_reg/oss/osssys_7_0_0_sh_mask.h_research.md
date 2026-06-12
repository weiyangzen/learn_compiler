# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/oss/osssys_7_0_0_sh_mask.h

## Purpose

This header defines the OSSSYS 7.0.0 register field layout for the AMD DRM register database. It supplies bit shift and bit mask macros for fields inside the registers named by the same-version offset header, allowing driver code to construct, update, and decode register values without hard-coding bit positions.

The file is generated-style preprocessor data. It covers 124 register sections, with 433 `__SHIFT` macros and 439 mask macros. It has no functions, objects, or runtime state.

## Important APIs/data structures

- Include guard: `_osssys_7_0_0_SH_MASK_HEADER`.
- Field macros follow the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. For example, `IH_RB_CNTL__RB_ENABLE__SHIFT` and `IH_RB_CNTL__RB_ENABLE_MASK` describe the enable bit in `IH_RB_CNTL`.
- VMID lookup fields: `IH_VMID_*_LUT__PASID_*` and `IH_VMID_*_LUT_MM__PASID_*` define 16-bit PASID fields for standard and MM VMID lookup tables.
- Cookie fields: `IH_COOKIE_0` through `IH_COOKIE_7` define interrupt metadata such as client ID, source ID, ring ID, VM ID, timestamps, PASID source, and context ID segments.
- Ring buffer control fields: `IH_RB_CNTL` and `IH_RB_CNTL_RING1` expose enable, size, drain, overflow, memory client, VMID, and address-space fields; `IH_RB_RPTR`, `IH_RB_WPTR`, base, writeback, and doorbell fields define pointer and address layout.
- Control/status fields: `IH_CNTL`, `IH_CNTL2`, `IH_STATUS`, clock control, memory power controls, retry/flood controls, MSI storm controls, last interrupt info, and perf counter fields.
- Virtualization and client routing fields: `IH_ACTIVE_FCN_ID`, `IH_VIRT_RESET_REQ`, `IH_CLIENT_CFG*`, `IH_CID_REMAP*`, `IH_CHICKEN`, and interrupt-drop match/mask fields.
- MMHUB fields: `IH_MMHUB_CNTL__UNITID`, `IH_MMHUB_CNTL__IV_TLVL`, and `IH_MMHUB_CNTL__WPTR_WB_TLVL`.

## Control flow

There is no runtime control flow. The header only exposes macros behind an include guard. Any effective control flow comes from callers using these constants in read-modify-write sequences, register initialization tables, interrupt handling paths, or debug/status decoding.

The field macros encode a common usage pattern: shift an input value by `__SHIFT`, mask it with the matching `_MASK`, and combine it with other fields for writes; or mask a register value and shift it back down for reads.

## Dependencies

This file has no `#include` directives and depends only on the C preprocessor and integer constant expression semantics. The constants depend semantically on the OSSSYS 7.0.0 hardware register field specification.

It is designed to be used with `osssys_7_0_0_offset.h`. The offset header tells callers where a register is, while this header tells callers how to interpret or build the register value.

## Integration points

- AMDGPU interrupt handler code uses the ring, doorbell, overflow, status, rate-limit, retry, flood, MSI storm, and last-interrupt fields when programming and diagnosing interrupt delivery.
- Virtualization and SR-IOV paths use active function, virtual reset, VF status, client routing, CID remap, and interrupt-drop fields.
- Debug and error reporting paths can decode GPU IOV violation logs, cookie reconstruction violations, credit errors, MMHUB errors, scratch, DSM match, and client-credit status fields.
- Generated register helper macros in AMDGPU commonly consume this naming style directly, so field names and suffix conventions are integration contracts as much as numeric values.

## Risks

- A wrong mask or shift silently corrupts register programming while still compiling. For example, an incorrect ring buffer size, pointer, VMID, or memory-space field can break interrupt delivery or address the wrong memory domain.
- Some masks reserve high bits or whole-register fields. The header does not say whether reserved bits must be preserved, written as zero, or ignored; callers must follow hardware-specific read-modify-write rules.
- Field names encode semantics but not valid enumerated values. Code must still know valid values for fields such as memory client swap/snoop, MC space, interface type, client type, storm controls, and interrupt-drop mode.
- Mask suffixes are macro identifiers, not type-safe APIs. Mixed-version includes can compile if names overlap, but 7.0.0 field definitions may not be valid for another OSSSYS generation.
- Several registers include clear, overflow, reset, or error-status bits. Misusing masks in generic write paths can acknowledge or clear hardware state unintentionally.

## Test/build signals

- Build coverage should catch syntax errors, duplicate incompatible macro definitions, and missing include guards when AMDGPU code includes this header.
- Mechanical validation should compare each register section with the same-version offset table and verify that expected registers have field definitions.
- Bitfield validation can check that masks align with their shifts and do not unintentionally overlap within a register except for documented whole-register or alias patterns.
- Hardware or emulator testing is needed for semantic validation. Useful runtime signals include successful interrupt ring initialization, correct write pointer/read pointer updates, overflow handling, VF ring status reporting, interrupt drop behavior, and readable diagnostic logs.
