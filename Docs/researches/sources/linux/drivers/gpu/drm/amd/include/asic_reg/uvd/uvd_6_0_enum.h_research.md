# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/uvd/uvd_6_0_enum.h

## Purpose

`uvd_6_0_enum.h` defines named numeric values used with UVD 6.0 register fields and firmware command interfaces. It is a compile-time value dictionary for AMDGPU code, turning raw register encodings into typed C enum constants for firmware commands, debug block selection, surface formats, tiling modes, cache policies, performance monitor modes, and memory power-control selectors.

The file is large because it includes both UVD-specific values and wider GPU address/surface/debug enumerations needed by generated register descriptions. It contains 65 `typedef enum` blocks.

## Important APIs/Data Structures

The public data structures are C enum types. Important groups include:

- `UVDFirmwareCommand`, with firmware command IDs such as fence, trap, decoded address, macroblock address, display address, end-of-decode, display pitch/tiling, bitstream address, and bitstream size.
- `DebugBlockId` plus scaled variants `DebugBlockId_BY2`, `DebugBlockId_BY4`, `DebugBlockId_BY8`, and `DebugBlockId_BY16`, which provide debug block IDs and pre-scaled encodings.
- Address and tiling enums such as `ArrayMode`, `PipeTiling`, `BankTiling`, `GroupInterleave`, `RowTiling`, `BankSwapBytes`, `SampleSplitBytes`, `NumPipes`, `PipeInterleaveSize`, `BankInterleaveSize`, `NumShaderEngines`, `ShaderEngineTileSize`, `NumGPUs`, `MultiGPUTileSize`, `RowSize`, `NumLowerPipes`, `TileSplit`, `SampleSplit`, `PipeConfig`, `NumBanks`, `BankWidth`, `BankHeight`, `BankWidthHeight`, and `MacroTileAspect`.
- Format enums such as `DepthFormat`, `ZFormat`, `StencilFormat`, `CmaskMode`, `QuadExportFormat`, `QuadExportFormatOld`, `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, `IMG_DATA_FORMAT`, `BUF_NUM_FORMAT`, and `IMG_NUM_FORMAT`.
- Control and policy enums such as `GATCL1RequestType`, `TCC_CACHE_POLICIES`, `MTYPE`, `PERFMON_COUNTER_MODE`, `PERFMON_SPM_MODE`, `MEM_PWR_FORCE_CTRL`, `MEM_PWR_FORCE_CTRL2`, `MEM_PWR_DIS_CTRL`, `MEM_PWR_SEL_CTRL`, and `MEM_PWR_SEL_CTRL2`.

The largest tables are `DebugBlockId` with 255 entries, `DebugBlockId_BY2` with 120 entries, `SurfaceFormat` with 64 entries, and `IMG_DATA_FORMAT` with 64 entries.

## Control Flow

There is no executable control flow. The file consists of enum declarations behind the `UVD_6_0_ENUM_H` include guard.

The implied use flow is:

1. Driver code selects a register field from `uvd_6_0_sh_mask.h`.
2. It selects a legal encoded value from this enum header.
3. It shifts and masks that value into the register payload.
4. Hardware or firmware interprets the encoded value according to the UVD 6.0 register contract.

## Dependencies

This header has no includes and requires only a C compiler that accepts named enums. Its semantic dependency is the UVD 6.0 register specification: enum constants must match the bit-field encodings consumed by firmware, memory tiling logic, debug infrastructure, performance counters, and power-control hardware.

It complements `uvd_6_0_d.h` for register addresses and `uvd_6_0_sh_mask.h` for field positions. Consumers need all three categories when writing a named value to a named field in a named register.

## Integration Points

The enums integrate with register programming and firmware command submission paths:

- `UVDFirmwareCommand` values are used with command/data registers such as `mmUVD_GPCOM_VCPU_CMD` and `mmUVD_GPCOM_VCPU_DATA*`.
- Tiling, array, bank, pipe, and surface-format enums map naturally to address configuration fields such as `UVD_UDEC_ADDR_CONFIG`, `UVD_UDEC_DB_ADDR_CONFIG`, `UVD_UDEC_DBW_ADDR_CONFIG`, `UVD_MIF_*_ADDR_CONFIG`, and `UVD_JPEG_ADDR_CONFIG`.
- `PERFMON_*`, `DebugBlockId*`, cache policy, and memory power enums support diagnostic, performance, cache, and low-power register fields in the broader generated ASIC register set.

Because the enum names are globally visible C identifiers, this header is intended for controlled inclusion in ASIC register code rather than broad unrelated subsystems.

## Risks

The major risk is semantic mismatch. Enums provide names and type tags, but C does not enforce that a given enum value is used only with its matching register field. A caller can still shift a color format into a tiling field if the code is wrong.

Generated enum tables are also vulnerable to version drift. Values that are valid for UVD 6.0 may differ in later ASIC generations. Reusing these enums across generations without checking the matching register specification can cause decode, memory layout, or debug failures.

Large debug and format tables are easy to corrupt with manual edits. A single changed numeric value may affect only rare debug, format, or tiling paths and therefore escape normal compile testing.

## Test/Build Signals

Build signals include successful compilation of UVD 6.0 code and absence of enum redefinition conflicts when combined with other ASIC register headers. The file itself has no functions to unit test.

Runtime signals include successful firmware command handling, correct decode buffer layout for tiled and linear surfaces, correct handling of image and buffer formats, valid debug-block selection, stable performance counter programming, and expected memory power-control behavior.
