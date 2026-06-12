# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/rsmu/rsmu_0_0_2_sh_mask.h

## Purpose
This generated AMDGPU register-field header defines the bit layout for `RSMU_UMC_INDEX_REGISTER_NBIF_VG20_GPU`. It supplies the masks and shifts needed to build or decode indexed UMC register accesses through the RSMU/NBIF VG20 path.

## Important APIs/Data Structures
- `RSMU_UMC_INDEX_REGISTER_NBIF_VG20_GPU__RSMU_UMC_INDEX_WREN__SHIFT` defines bit 0 as the starting position for the write-enable/index field.
- `RSMU_UMC_INDEX_REGISTER_NBIF_VG20_GPU__RSMU_UMC_INDEX_INSTANCE__SHIFT` defines bit 16 as the starting position for the UMC instance selector.
- `RSMU_UMC_INDEX_REGISTER_NBIF_VG20_GPU__RSMU_UMC_INDEX_MODE_EN__SHIFT` defines bit 31 as the mode-enable bit position.
- `RSMU_UMC_INDEX_REGISTER_NBIF_VG20_GPU__RSMU_UMC_INDEX_WREN_MASK` defines the low 16-bit mask `0x0000FFFFL`.
- `RSMU_UMC_INDEX_REGISTER_NBIF_VG20_GPU__RSMU_UMC_INDEX_INSTANCE_MASK` defines the instance mask `0x000F0000L`.
- `RSMU_UMC_INDEX_REGISTER_NBIF_VG20_GPU__RSMU_UMC_INDEX_MODE_EN_MASK` defines the high-bit mode-enable mask `0x80000000L`.

## Control Flow
This header has no runtime control flow. It is consumed through compile-time macro expansion when code composes a 32-bit register value or extracts fields from a value read from `RSMU_UMC_INDEX_REGISTER_NBIF_VG20_GPU`.

## Dependencies
- The file has no direct include dependencies.
- It is meant to be used with `rsmu_0_0_2_offset.h`, which provides the corresponding `mmRSMU_UMC_INDEX_REGISTER_NBIF_VG20_GPU` offset and base-index macros.
- Consumers depend on AMDGPU register helpers outside this header to perform the actual hardware reads and writes.

## Integration Points
- UMC index programming can combine `RSMU_UMC_INDEX_WREN`, `RSMU_UMC_INDEX_INSTANCE`, and `RSMU_UMC_INDEX_MODE_EN` fields into one register value before writing the paired offset.
- Decode paths can isolate the selected instance or mode state by applying the masks and shifts defined here.
- The field names mirror the register macro name, which keeps generated register descriptions consistent across offset and shift/mask headers.

## Risks
- The low 16 bits are reserved for `RSMU_UMC_INDEX_WREN`; callers must not treat it as a single-bit flag just because of the `WREN` suffix.
- `RSMU_UMC_INDEX_MODE_EN` uses bit 31, so code must preserve unsigned 32-bit semantics when composing values with `0x80000000L`.
- Instance selection is only four bits wide under mask `0x000F0000L`; unchecked instance values can overflow into adjacent register fields.

## Test/Build Signals
- Compile-time signal is successful use of the generated field macros by RSMU/UMC consumers.
- Runtime signal is correct indexed UMC access for different instances and modes when the composed register values are written through the paired offset.
- There is no direct unit-test surface in this header; validation is through register programming behavior and hardware bring-up paths on the matching ASIC generation.
