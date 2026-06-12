# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/oss/osssys_7_1_0_offset.h

## Purpose

This header is the OSSSYS 7.1.0 register offset map for the AMD DRM driver register database. It exposes symbolic `reg...` macros for the `osssys_osssysdec` address block, with the documented block base address `0x4280`, so driver code can address OSSSYS interrupt handler, semaphore, virtualization, client configuration, interrupt-drop, and MMHUB registers by name.

Like the 7.0.0 offset file, this is generated-style preprocessor data rather than executable code. It contains 124 address-bearing `reg...` macros and matching `*_BASE_IDX` macros. Every base index value is `0`.

## Important APIs/data structures

- Include guard: `_osssys_7_1_0_OFFSET_HEADER`.
- Register address macros: `regIH_*`, `regSEM_*`, and register-section sentinel names. Values are offsets relative to the OSSSYS block base.
- Base index macros: one `*_BASE_IDX` macro per register address macro, all currently selecting base index `0`.
- Shared early register layout: VMID LUTs, MM VMID LUTs, cookies, ring buffer registers, doorbell registers, retry/version/control/status, DSM matching, VF/RB status, flood status, diagnostic, MSI storm, and last interrupt info offsets largely match the OSSSYS 7.0.0 table through the common interrupt-handler region.
- 7.1.0-specific additions and layout differences: `regIH_VMID_LUT_INDEX` appears at `0x0028`; the late semaphore boundary is `regSEM_REGISTER_LAST_PART2` at `0x011f`; the virtualization/client-config region starts at `regIH_VIRT_RESET_REQ` `0x0120`; `regIH_ACTIVE_FCN_ID` is not present; and `regIH_MMHUB_CNTL` is at `0x0147`.

## Control flow

There is no runtime control flow in this header. Compile-time behavior is limited to the include guard. Runtime behavior is determined by whichever AMDGPU code uses these constants to access hardware registers.

Consumers typically select this header based on ASIC/IP version, pass a `reg...` macro and base index into register accessor helpers, and pair the address constants with a same-generation shift/mask header for field manipulation.

## Dependencies

This header has no direct source includes and only requires the C preprocessor. Its real dependency is the OSSSYS 7.1.0 hardware register map.

It should be paired with field mask definitions that match OSSSYS 7.1.0. If a dedicated 7.1.0 mask header is absent or shared with another version, the integration layer must ensure the field layouts are actually compatible for every used register.

## Integration points

- AMDGPU interrupt handler setup and servicing code can use the shared `IH_RB_*`, doorbell, control, status, flood, retry, MSI storm, and diagnostic register names.
- Version-aware hardware initialization code must choose this file for devices with the OSSSYS 7.1.0 layout.
- VMID/PASID programming paths may use the added `regIH_VMID_LUT_INDEX` register, which does not appear in the 7.0.0 offset header.
- Virtualization and client-routing code must use the rebased late offsets for `IH_VIRT_RESET_REQ`, `IH_CLIENT_CFG*`, `IH_CID_REMAP*`, `IH_CHICKEN`, interrupt-drop match/mask registers, and `IH_MMHUB_CNTL`.

## Risks

- The early parts of the 7.0.0 and 7.1.0 maps are similar enough that an incorrect include can compile cleanly, but late-region MMIO accesses would target different offsets.
- The 7.1.0 table omits `regIH_ACTIVE_FCN_ID` while 7.0.0 includes it at `0x0180`. Shared driver code must guard any use of that register by IP version or capability.
- The late region is compacted relative to 7.0.0: for example, `regIH_VIRT_RESET_REQ` is `0x0120` instead of `0x0181`, and `regIH_MMHUB_CNTL` is `0x0147` instead of `0x01a7`. This is a high-risk area for copy/paste mistakes.
- The header does not describe side effects, access width, reset values, or reserved ranges. Callers need the matching hardware programming model.
- All base indices are `0`; any future multi-base address block variant would need regenerated constants and careful consumer review.

## Test/build signals

- AMDGPU build coverage verifies preprocessor syntax, include guard behavior, and references to 7.1.0 register names.
- Static validation can compare this table against the 7.0.0 table and flag intentional deltas: `regIH_VMID_LUT_INDEX`, the absence of `regIH_ACTIVE_FCN_ID`, and the rebased late virtualization/client-config range.
- Mechanical checks should ensure each address-bearing macro has a corresponding `*_BASE_IDX` macro and that macro names conform to generated register naming conventions.
- Hardware runtime signals include successful interrupt ring setup, VMID LUT indexing, VF reset/configuration behavior, interrupt drop matching, MMHUB interrupt integration, and absence of MMIO faults or unexpected interrupt-handler errors on OSSSYS 7.1.0 hardware.
