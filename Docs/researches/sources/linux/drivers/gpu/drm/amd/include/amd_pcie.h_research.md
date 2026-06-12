# Research: sources/linux/drivers/gpu/drm/amd/include/amd_pcie.h

## Purpose

This header defines AMDGPU PCIe capability bit masks for link speed and lane width. The masks distinguish system/chipset-supported capabilities from ASIC-supported capabilities and provide default masks used by driver power-management and PCIe configuration code.

## Important APIs/Data Structures

- `CAIL_PCIE_LINK_SPEED_SUPPORT_GEN1` through `GEN5` occupy the high 16 bits and represent platform/driver-supported PCIe generations.
- `CAIL_ASIC_PCIE_LINK_SPEED_SUPPORT_GEN1` through `GEN5` occupy the low 16 bits and represent ASIC hardware-supported generations.
- `CAIL_PCIE_LINK_SPEED_SUPPORT_MASK`, `CAIL_ASIC_PCIE_LINK_SPEED_SUPPORT_MASK`, and their shift constants describe extraction boundaries.
- Lane-width masks mirror the same split: `CAIL_PCIE_LINK_WIDTH_SUPPORT_X1` through `X32` in the high 16 bits and `CAIL_ASIC_PCIE_LINK_WIDTH_SUPPORT_X1` through `X32` in the low 16 bits.
- `AMDGPU_DEFAULT_PCIE_GEN_MASK`, `AMDGPU_DEFAULT_PCIE_MLW_MASK`, and `AMDGPU_DEFAULT_ASIC_PCIE_MLW_MASK` define conservative default speed and maximum-lane-width capabilities.

## Control Flow

- There is no control flow in this header.
- Consumers OR together the capability bits, mask off system or ASIC halves, and select a negotiated generation or lane width using helper logic elsewhere.
- Default masks provide fallback policy when platform data does not expose more specific capabilities.

## Dependencies

- The header has no includes and no type dependencies.
- It is included by `amd_pcie_helpers.h`, which implements inline selection helpers using these constants.
- It depends on consumers preserving the high-half system and low-half ASIC encoding convention.

## Integration Points

- PowerPlay/SMU and DPM code use these masks to constrain requested PCIe generation and lane-width states.
- ACPI/ATCS PCIe performance requests can be translated into these capability masks before hardware programming.
- ASIC-specific tables can combine platform and hardware capability bits to decide legal PCIe states.

## Risks

- Mixing system and ASIC masks without applying the correct mask/shift can produce invalid capability decisions.
- The default generation mask includes platform Gen1/Gen2 and ASIC Gen1/Gen2/Gen3 only; newer platforms need explicit capability data to use Gen4/Gen5.
- Lane-width values include X12 and X32, which are not part of every platform's normal capability set and must not be assumed valid unless advertised.

## Test/Build Signals

- Build signal: any file including `amd_pcie_helpers.h` must see these definitions.
- Unit signal: masking a combined capability word should isolate high 16-bit platform support and low 16-bit ASIC support.
- Runtime signal: negotiated PCIe DPM states should never exceed both platform and ASIC capabilities.
- Failure signal: link training failures or unexpected downtraining after DPM changes can indicate incorrect mask interpretation.
