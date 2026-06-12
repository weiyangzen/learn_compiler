# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/oss/osssys_7_0_0_offset.h

## Purpose

This header is the OSSSYS 7.0.0 register offset map for the AMD DRM driver register database. It exposes symbolic `reg...` names for the `osssys_osssysdec` address block, whose documented base address is `0x4280`, so driver code can refer to interrupt handler, semaphore, virtualization, client configuration, interrupt-drop, and MMHUB control registers without embedding raw offsets.

The file is generated-style C preprocessor data rather than executable code. It contains 124 address-bearing `reg...` macros and a matching `*_BASE_IDX` macro for each register. All base index values in this file are `0`, meaning consumers select the first register base when composing an MMIO address.

## Important APIs/data structures

- Include guard: `_osssys_7_0_0_OFFSET_HEADER`.
- Register address macros: names of the form `regIH_*`, `regSEM_*`, and sentinel `reg*_REGISTER_LAST_PART*` entries. Values are register offsets relative to the OSSSYS block base, such as `regIH_RB_CNTL` at `0x0080`.
- Base index macros: names of the form `regIH_RB_CNTL_BASE_IDX`. These pair with the corresponding offset macro for register accessor helpers that take a register base table index.
- VMID and cookie groups: `regIH_VMID_0_LUT` through `regIH_VMID_15_LUT`, `regIH_VMID_0_LUT_MM` through `regIH_VMID_15_LUT_MM`, and `regIH_COOKIE_0` through `regIH_COOKIE_7`.
- Interrupt ring groups: primary ring registers at `regIH_RB_CNTL`, `regIH_RB_RPTR`, `regIH_RB_WPTR`, `regIH_RB_BASE`, writeback address registers, doorbell registers, and ring1 variants such as `regIH_RB_CNTL_RING1`.
- Status, debug, and fault groups: `regIH_STATUS`, perf counters, DSM match registers, VF/RB status registers, flood status, credit errors, GPU IOV violation logs, and last interrupt info registers.
- Late virtualization/client configuration group: `regIH_ACTIVE_FCN_ID`, `regIH_VIRT_RESET_REQ`, client config index/data registers, CID remap registers, `regIH_CHICKEN`, interrupt-drop match registers, `regIH_MMHUB_CNTL`, and section terminator `regIH_REGISTER_LAST_PART1`.

## Control flow

There is no runtime control flow in this file. The only compile-time flow is normal include-guard behavior: if `_osssys_7_0_0_OFFSET_HEADER` is not defined, the macro table is made visible and then closed by `#endif`.

Operational control flow is supplied by users of the macros. Typical consumers combine an offset macro and its `BASE_IDX` with AMDGPU register access helpers, then use the companion shift/mask header for bitfield assembly or extraction.

## Dependencies

This header has no `#include` directives and depends only on the C preprocessor. Its semantic dependency is the OSSSYS 7.0.0 hardware register specification: the macro values must match the hardware block layout.

For useful integration, it is normally paired with the same-version field definition header, `osssys_7_0_0_sh_mask.h`, because this file names register locations while the companion header names the fields inside those registers.

## Integration points

- AMDGPU register access code includes this generated offset table to avoid raw numeric register constants.
- Interrupt handler setup and servicing code can use the `IH_RB_*`, `IH_DOORBELL_*`, `IH_CNTL*`, status, flood, retry, and client-credit registers.
- Virtualization and SR-IOV paths can use `IH_ACTIVE_FCN_ID`, `IH_VIRT_RESET_REQ`, `IH_CLIENT_CFG*`, `IH_CID_REMAP*`, and VF ring status registers.
- Hardware generation selection code must include this 7.0.0 table only for ASICs whose OSSSYS block uses this layout. The nearby 7.1.0 offset table has mostly shared early offsets but a different late-region layout.

## Risks

- Register values are ABI-like constants. A wrong offset can make the driver read or write an unrelated hardware register, which is often more dangerous than a normal software bug.
- The file does not encode access permissions, reset values, volatile behavior, or write-one-to-clear semantics. Callers must know the hardware programming model from other generated headers or specifications.
- The late range differs from OSSSYS 7.1.0: 7.0.0 places `regSEM_REGISTER_LAST_PART2` at `0x017f`, `regIH_ACTIVE_FCN_ID` at `0x0180`, `regIH_VIRT_RESET_REQ` at `0x0181`, and `regIH_MMHUB_CNTL` at `0x01a7`. Accidentally using the 7.1.0 offset header on 7.0.0 hardware would misaddress this region.
- Because every `*_BASE_IDX` is `0`, any future multi-base variant would require regenerated constants and matching updates in consumers that assume one base.
- Generated header churn can be large and hard to review manually; mechanical validation against the register source is more reliable than spot checks.

## Test/build signals

- Compile coverage is the main signal: any include-guard, macro-name, or syntax regression should surface during AMDGPU driver builds that include this header.
- Static checks can verify that every address-bearing `reg...` macro has a corresponding `*_BASE_IDX` macro and that all base index values remain expected for this IP block.
- Version consistency checks should pair this file with `osssys_7_0_0_sh_mask.h` and not with 7.1.0-specific offsets.
- Runtime validation is indirect and hardware-dependent: interrupt ring setup, doorbell read pointers, VF status reporting, interrupt flooding controls, and virtualization reset/configuration behavior exercise the macro values.
