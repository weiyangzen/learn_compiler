# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_1_enum.h

## Purpose
This header provides SMU 7.1.1 numeric constants and C enum types for AMDGPU register fields, firmware messages, surface formats, tiling modes, debug block IDs, cache policy, memory type, and performance monitor settings. It complements address-definition headers by giving code named values to write into register fields or firmware command channels.

The file is a hardware contract table rather than executable logic. Its value is in keeping symbolic names aligned with the numeric encodings expected by SMU 7.1.1 hardware and firmware.

## Important APIs/Data Structures
- Include guard: `SMU_7_1_1_ENUM_H` gates the declaration block.
- Top-level `#define` constants describe ranges and firmware metadata, including `CG_SRBM_START_ADDR`, `CG_SRBM_END_ADDR`, RCU/SFP/SAMU/SMU key address metadata, `SMC_VERSION_MAJOR`, `SMC_VERSION_MINOR`, `SMC_HEADER_SIZE`, and `ROM_SIGNATURE`.
- SMC message IDs define host-to-firmware commands such as `SMC_MSG_TEST`, PHY and DDI PHY on/off messages, PLL control messages, cache flushes, BAPM/TDC/LPM/HTC/TDP/loadline configuration, PM enable/disable, reset, and voltage.
- Addressing and tiling enums include `SurfaceEndian`, `ArrayMode`, `PipeTiling`, `BankTiling`, `GroupInterleave`, `RowTiling`, `BankSwapBytes`, `SampleSplitBytes`, `NumPipes`, `PipeInterleaveSize`, `BankInterleaveSize`, `NumShaderEngines`, `ShaderEngineTileSize`, `NumGPUs`, `MultiGPUTileSize`, `RowSize`, and `NumLowerPipes`.
- Debug block enums include the full `DebugBlockId` list and legacy or reduced-stride variants `DebugBlockId_OLD`, `DebugBlockId_BY2`, `DebugBlockId_BY4`, `DebugBlockId_BY8`, and `DebugBlockId_BY16`.
- Render, depth, color, and texture format enums include `ColorTransform`, `CompareRef`, `DepthFormat`, `ZFormat`, `StencilFormat`, `CmaskMode`, `QuadExportFormat`, `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, `IMG_DATA_FORMAT`, `BUF_NUM_FORMAT`, and `IMG_NUM_FORMAT`.
- Surface layout and memory behavior enums include `TileType`, `NonDispTilingOrder`, `MicroTileMode`, `TileSplit`, `SampleSplit`, `PipeConfig`, `NumBanks`, `BankWidth`, `BankHeight`, `BankWidthHeight`, `MacroTileAspect`, `GATCL1RequestType`, `TCC_CACHE_POLICIES`, `MTYPE`, `SurfaceTiling`, `SurfaceArray`, `ColorArray`, and `DepthArray`.
- Performance monitor and SIMD metadata include `PERFMON_COUNTER_MODE`, `PERFMON_SPM_MODE`, and `ENUM_NUM_SIMD_PER_CU`.

## Control Flow
There is no runtime control flow. The preprocessor exposes constants and the compiler records enum values for C code that includes the header.

The implied use flow is:
- Code selects an enum value or `SMC_MSG_*` macro matching the hardware operation it needs.
- The value is encoded into a register field, packet field, debug selector, or SMC message register defined elsewhere.
- Hardware or firmware interprets the numeric value according to the SMU 7.1.1 register specification.

## Dependencies
- The header depends only on standard C enum syntax and the preprocessor.
- It has no local includes, so it can be included by low-level register headers and driver source without bringing in additional dependencies.
- Consumers depend on matching register address and bitfield headers to know where these values are placed.
- Runtime correctness depends on the target ASIC and SMU firmware using the SMU 7.1.1 encodings represented here.

## Integration Points
- Integrates with AMDGPU SMU command submission through `SMC_MSG_*` values written to SMC message registers.
- Integrates with graphics memory layout programming through tiling, bank, pipe, row, sample split, and surface format enums.
- Integrates with debug/performance collection code through debug block selectors and `PERFMON_*` modes.
- Integrates with render/depth/color setup code through compare, depth, stencil, color, image, buffer, and numeric format encodings.
- Works alongside `smu_7_1_1_d.h`, which defines the register addresses that receive many of these enum or macro values.

## Risks
- Numeric enum values are ABI-like hardware encodings. Renumbering, sorting, or merging reserved entries can silently change programmed register values.
- Multiple enum families describe similar concepts with different encodings, such as color formats versus surface formats, or buffer data formats versus image data formats. Accidentally substituting one family for another may compile because they are C enums, but the hardware field may receive the wrong encoding.
- Debug block variants with `_OLD`, `_BY2`, `_BY4`, `_BY8`, and `_BY16` are intentionally different selector spaces; using the wrong variant can target the wrong debug block.
- Reserved values are explicitly represented and should not be removed, because they preserve field width and documented numeric positions.
- The header has no type-safe namespace beyond C enum tags and macro names, so macro collisions or broad includes can affect unrelated low-level code.

## Test/Build Signals
- Compile signal: AMDGPU code including this header should compile without enum redefinition or macro collision errors.
- Static signal: enum values should remain stable against the generated hardware specification, especially SMC message IDs and format/tiling encodings.
- Runtime signal, when tested on matching hardware, would include successful SMC command handling, correct surface tiling and format programming, valid debug block selection, and sensible performance monitor sampling.
- Review signal: companion changes to address or bitfield headers should be checked with this file so field values, message IDs, and target registers remain aligned.
