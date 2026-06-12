# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_3_enum.h

## Purpose

`smu_7_1_3_enum.h` defines SMU 7.1.3 constants and C enum types that name hardware-encoded values. It complements address headers by describing legal values for SMC messages, firmware/ROM metadata, tiling modes, debug block identifiers, color/depth/surface formats, cache and memory attributes, performance monitor modes, and memory power-control selections.

## Important APIs/Data Structures

- Include guard: `SMU_7_1_3_ENUM_H`.
- Top-level constants: `CG_SRBM_START_ADDR`, `CG_SRBM_END_ADDR`, `RCU_*`, `SFP_*`, `SAMU_KEY_*`, `SMU_KEY_*`, `SMC_VERSION_MAJOR`, `SMC_VERSION_MINOR`, `SMC_HEADER_SIZE`, and `ROM_SIGNATURE`.
- SMC message IDs: `SMC_MSG_TEST`, PHY/DDI/CASCADE PLL power messages, cache flush messages, BAPM/TDC/HTC/thermal/voltage/TDP configuration messages, PM enable/disable messages, reset, and voltage commands.
- Tiling and address enums: `SurfaceEndian`, `ArrayMode`, `PipeTiling`, `BankTiling`, `GroupInterleave`, `RowTiling`, `BankSwapBytes`, `SampleSplitBytes`, `NumPipes`, `PipeInterleaveSize`, `BankInterleaveSize`, `NumShaderEngines`, `ShaderEngineTileSize`, `NumGPUs`, `MultiGPUTileSize`, `RowSize`, `NumLowerPipes`, `TileType`, `MicroTileMode`, `TileSplit`, `SampleSplit`, `PipeConfig`, `NumBanks`, `BankWidth`, `BankHeight`, `BankWidthHeight`, and `MacroTileAspect`.
- Debug block enums: `DebugBlockId`, `DebugBlockId_OLD`, `DebugBlockId_BY2`, `DebugBlockId_BY4`, `DebugBlockId_BY8`, and `DebugBlockId_BY16` map debug-client encodings at different grouping granularities.
- Format enums: `ColorTransform`, `CompareRef`, `ReadSize`, `DepthFormat`, `ZFormat`, `StencilFormat`, `CmaskMode`, `QuadExportFormat`, `QuadExportFormatOld`, `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, `IMG_DATA_FORMAT`, `BUF_NUM_FORMAT`, and `IMG_NUM_FORMAT`.
- Runtime policy enums: `GATCL1RequestType`, `TCC_CACHE_POLICIES`, `MTYPE`, `PERFMON_COUNTER_MODE`, `PERFMON_SPM_MODE`, `SurfaceTiling`, `SurfaceArray`, `ColorArray`, `DepthArray`, `ENUM_NUM_SIMD_PER_CU`, `MEM_PWR_FORCE_CTRL`, `MEM_PWR_FORCE_CTRL2`, `MEM_PWR_DIS_CTRL`, `MEM_PWR_SEL_CTRL`, and `MEM_PWR_SEL_CTRL2`.

## Control Flow

There is no executable control flow in the header. It influences control flow in consumers by providing switch values and register-field values:

1. SMC callers select one of the `SMC_MSG_*` constants, then send it through the message registers defined in the companion address header.
2. Graphics memory and surface setup code selects enum values for tiling, array layout, pipe/bank configuration, and format fields before programming hardware registers.
3. Debug and performance-monitor code maps a selected hardware block to one of the debug block enum values, possibly using the BY2/BY4/BY8/BY16 variants when an interface encodes grouped clients.
4. Memory power-management code selects one of the force, disable, or dynamic policy enums and writes that encoded value into the appropriate register field.

## Dependencies

This file has no include dependencies and declares only constants and enum typedefs. Its practical dependencies are the register address and bitfield headers that provide where these values are written. The enum values are ABI-like hardware encodings; they depend on the SMU 7.1.3 register specification and on firmware interpreting SMC message IDs consistently with `SMC_VERSION_MAJOR` 7 and `SMC_VERSION_MINOR` 0.

## Integration Points

- `SMC_MSG_*` constants integrate with SMC mailbox registers from the address header, especially message, response, and argument registers.
- Tiling, pipe, bank, sample-split, and surface-format enums integrate with graphics memory layout programming and surface descriptor fields.
- Color, depth, stencil, buffer, and image format enums integrate with rendering, texture, buffer, and export configuration fields.
- Debug block identifiers integrate with debug, trace, and performance-monitor register programming.
- `PERFMON_COUNTER_MODE` and `PERFMON_SPM_MODE` integrate with counter collection and streaming performance monitor setup.
- `MEM_PWR_*` enums integrate with memory power-state controls and policy-selection fields.

## Risks

- Enum names are not type-safe at the hardware boundary. C will allow many enum values to be assigned to integer fields, so consumers must match each enum family to the correct register field.
- Several enum families contain similar concepts with different encodings, such as `ArrayMode`, `SurfaceTiling`, `SurfaceArray`, `ColorArray`, and `DepthArray`; mixing them can compile but program invalid layouts.
- `DebugBlockId` and older or grouped debug block enums are not interchangeable. Using a BY2/BY4/BY8/BY16 value in an interface expecting full block IDs would select the wrong client.
- Reserved values are explicitly present in performance and debug enums. They should remain named but generally not be emitted unless a hardware sequence requires them.
- Firmware message IDs are sparse: for example reset and voltage commands are not contiguous with the lower configuration range. Consumers should use names rather than arithmetic over message IDs.

## Test/Build Signals

- Compile signal: the header should preprocess and compile on its own as C declarations because it contains only macros, typedef enums, and an include guard.
- Static validation signal: enum-name collisions, missing commas, or duplicate typedef names would fail compilation in consumers.
- Behavioral validation signal: SMC command tests should verify expected firmware responses for key `SMC_MSG_*` IDs on matching hardware.
- Graphics validation signal: tiling and format values need rendering, memory-layout, and surface-descriptor tests that exercise the enum encodings rather than just compiling them.
- Debug/performance validation signal: perfmon and debug-block selections should be tested against known block IDs and counter modes for SMU 7.1.3.
