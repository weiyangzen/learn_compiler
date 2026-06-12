# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/uvd/uvd_7_0_offset.h

## Purpose

`uvd_7_0_offset.h` defines UVD 7.0 register offsets and base-index metadata. Unlike the older UVD 6.0 address header, this file groups offsets by address block comments and emits a `_BASE_IDX` macro beside each `mm*` register macro. The base index tells register access helpers which register base block to use when translating the relative offset.

The file contains 187 preprocessor definitions: 93 `mm*` register offsets, 93 matching `*_BASE_IDX` definitions, and the include guard. It covers UVD power, decode, dynamic power-gating, ring-buffer, local-memory-interface, JPEG clock-gating, firmware status, VM control, VCPU cache, reset, semaphore, context, and status registers.

## Important APIs/Data Structures

The public API is the macro set:

- `mmUVD_*` and `mmJPEG_*` macros give relative register offsets.
- `mmUVD_*_BASE_IDX` and `mmJPEG_*_BASE_IDX` macros give the register base selector, which is consistently `1` in this file.

The register groups are organized by address-block comments:

- `uvd0_uvd_pg_dec` with base address `0x1fb00`, covering dynamic power-gating and DPG ring/cache registers such as `mmUVD_DPG_RBC_RB_CNTL`, `mmUVD_DPG_RBC_RB_BASE_LOW/HIGH`, `mmUVD_DPG_RBC_RB_WPTR`, and `mmUVD_DPG_LMI_VCPU_CACHE_64BIT_BAR_*`.
- `uvd0_uvdnpdec` with base address `0x20000`, covering non-power-gated decode-facing registers such as `mmUVD_GPCOM_VCPU_*`, `mmUVD_UDEC_*`, `mmUVD_SUVD_CGC_*`, cache BARs, ring-buffer registers, and LMI RBC BARs.
- `uvd0_uvddec` with base address `0x20c00`, covering semaphore, context, CGC, LMI, firmware status, VCPU cache, reset, RBC, status, and timeout registers.

No functions, structs, or enums are declared.

## Control Flow

There is no executable control flow. The file is a guarded register-offset table with address-block comments.

The implied access flow is:

1. A UVD 7.0 driver path selects an `mm*` macro.
2. The register access layer combines the macro's relative offset with the matching `*_BASE_IDX` base selection.
3. The caller applies field masks from the matching UVD 7.0 mask header, if needed.
4. The caller performs the hardware read or write in the required sequence.

## Dependencies

This header has no includes. It depends on the UVD 7.0 generated register map and on AMDGPU register access helpers understanding the `*_BASE_IDX` convention.

It is conceptually paired with UVD 7.0 field/mask headers, which provide bit-level definitions for the registers listed here. It should not be mixed with UVD 5.0 or UVD 6.0 address headers because UVD 7.0 uses different block-relative offsets and exposes additional DPG/JRBC/JPEG-related registers.

## Integration Points

The file integrates with UVD 7.0 ASIC support paths that need to:

- manage dynamic power-gating ring-buffer state through `mmUVD_DPG_*`;
- send firmware commands through `mmUVD_GPCOM_VCPU_CMD` and `mmUVD_GPCOM_VCPU_DATA*`;
- configure decode and JPEG address layout through `mmUVD_UDEC_*` and `mmUVD_JPEG_ADDR_CONFIG`;
- program ring buffers through `mmUVD_RB_*`, `mmUVD_RBC_*`, `mmUVD_JRBC_*`, and related LMI BAR registers;
- configure clocks and resets through `mmUVD_CGC_*`, `mmUVD_SUVD_CGC_*`, `mmJPEG_CGC_*`, `mmUVD_POWER_STATUS*`, and `mmUVD_SOFT_RESET`;
- monitor firmware and context state through `mmUVD_FW_STATUS`, `mmUVD_STATUS`, `mmUVD_CONTEXT_ID`, and `mmUVD_CONTEXT_ID2`.

The `_BASE_IDX` macros are essential integration metadata for generated-register access patterns in newer AMD ASIC headers.

## Risks

The highest risk is address-base confusion. The numeric offsets are relative to documented address blocks, so ignoring `_BASE_IDX` or using an access helper that expects absolute offsets could target the wrong register.

Generation mismatch is also risky. UVD 7.0 introduces DPG and JRBC-related registers and uses block-relative offsets that differ from the flat UVD 6.0 address style. Accidentally using UVD 6.0 addresses with UVD 7.0 field logic, or the reverse, can break firmware boot, ring-buffer setup, power gating, or decode submission.

Because every register has a paired `_BASE_IDX`, incomplete additions are easy to miss in review. A new `mm*` macro without its base-index partner would likely fail only in consumers that use the generated access convention.

## Test/Build Signals

Compile-time signals include successful AMDGPU builds for UVD 7.0 ASIC support and absence of unresolved register or base-index macros. Static checks can verify that every `mm*` offset has a matching `*_BASE_IDX`.

Runtime validation includes successful firmware loading, DPG transitions, command submission, ring-buffer pointer updates, JPEG and decode operation, firmware status polling, interrupt/status handling, and reset recovery on UVD 7.0 hardware.
