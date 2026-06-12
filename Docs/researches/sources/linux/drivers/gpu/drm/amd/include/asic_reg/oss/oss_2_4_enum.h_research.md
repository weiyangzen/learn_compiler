# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/oss/oss_2_4_enum.h

## Purpose

This header defines symbolic enum values for the OSS 2.4 generated AMDGPU register interface. Where `oss_2_4_d.h` names register offsets and `oss_2_4_sh_mask.h` names bit positions, this file names the valid field values that driver code may place into those fields or decode from them.

The enums cover interrupt source ranges, performance counter selectors, SRBM indexed-client selectors, SDMA performance events, tiling and memory layout encodings, debug block identifiers, color/depth/stencil/surface formats, cache policies, memory types, performance monitor modes, and array/tiling helper encodings.

## Important APIs/Data Structures

The public interface is a collection of C `typedef enum` definitions. Important groups include:

- Interrupt and performance selection enums: `IH_CLIENT_ID`, `IH_PERF_SEL`, `SRBM_PERFCOUNT1_SEL`, and `SDMA_PERF_SEL`.
- SRBM routing enums: `SYS_GRBM_GFX_INDEX_SEL` and `SRBM_GFX_CNTL_SEL`, which encode client selections such as BIF, SDMA, UVD, VCE, ACP, SMU, SAM, ISP, and test blocks.
- Surface and address tiling enums: `SurfaceEndian`, `ArrayMode`, `PipeTiling`, `BankTiling`, `GroupInterleave`, `RowTiling`, `BankSwapBytes`, `SampleSplitBytes`, `NumPipes`, `PipeInterleaveSize`, `BankInterleaveSize`, `NumShaderEngines`, `ShaderEngineTileSize`, `NumGPUs`, `MultiGPUTileSize`, `RowSize`, and `NumLowerPipes`.
- Debug block enums: `DebugBlockId`, `DebugBlockId_OLD`, `DebugBlockId_BY2`, `DebugBlockId_BY4`, and `DebugBlockId_BY16`. These preserve several encodings for selecting debug clients or block identifiers.
- Graphics and memory format enums: `ColorTransform`, `CompareRef`, `ReadSize`, `DepthFormat`, `ZFormat`, `StencilFormat`, `CmaskMode`, `QuadExportFormat`, `QuadExportFormatOld`, `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, `IMG_DATA_FORMAT`, `BUF_NUM_FORMAT`, and `IMG_NUM_FORMAT`.
- Cache, memory, and performance monitor enums: `GATCL1RequestType`, `TCC_CACHE_POLICIES`, `MTYPE`, `PERFMON_COUNTER_MODE`, and `PERFMON_SPM_MODE`.
- Additional tiling/count helpers: `TileType`, `NonDispTilingOrder`, `MicroTileMode`, `TileSplit`, `SampleSplit`, `PipeConfig`, `NumBanks`, `BankWidth`, `BankHeight`, `BankWidthHeight`, `MacroTileAspect`, `SurfaceTiling`, `SurfaceArray`, `ColorArray`, `DepthArray`, and `ENUM_NUM_SIMD_PER_CU`.

## Control Flow

There is no executable control flow in the header. The values participate in compile-time and runtime register programming as constants:

1. Driver code chooses an enum constant that represents a hardware encoding.
2. The value is shifted and masked using field definitions from `oss_2_4_sh_mask.h`.
3. The composed register value is written to an offset from `oss_2_4_d.h`, or a register value is decoded and compared against these constants.

The enums are especially important in control paths that select performance counters, route indexed SRBM/GFX accesses, configure tiling/addressing, or decode debug state.

## Dependencies

This header is self-contained apart from its include guard, `OSS_2_4_ENUM_H`. It does not include other files.

Its practical dependencies are semantic:

- The enum numeric values must match the OSS 2.4 hardware field encodings.
- Consumers must use the matching mask/shift definitions for the same register generation.
- Some enum names are broad and generic, such as `ArrayMode`, `ColorFormat`, and `SurfaceFormat`; inclusion order and namespace collisions matter because these are unscoped C enums.

## Integration Points

This header integrates at register composition and decode sites:

- Interrupt handler code can use `IH_CLIENT_ID` ranges to classify source IDs.
- Performance monitoring code can program `IH_PERF_SEL`, `SRBM_PERFCOUNT1_SEL`, `SDMA_PERF_SEL`, `PERFMON_COUNTER_MODE`, and `PERFMON_SPM_MODE`.
- SRBM indexed access setup can use `SYS_GRBM_GFX_INDEX_SEL` and `SRBM_GFX_CNTL_SEL` when selecting target clients.
- Address, tiling, and surface setup code can use the tiling and format enums when programming HDP, SDMA, or graphics-facing registers.
- Debug and diagnostic code can use the debug block ID enums when selecting data from debug-index/data register pairs.

## Risks

The largest risk is that C enum constants are globally visible within a translation unit. Names such as `CONFIG_1_PIPE`, `ARRAY_LINEAR_GENERAL`, or `NUMBER_UNORM` can collide with other generated headers if incompatible versions are included together.

Other risks include:

- Reusing an enum value in the wrong register field because names are descriptive but not type-safe.
- Confusing old and new debug block identifier encodings.
- Assuming contiguous values where the hardware encoding has gaps.
- Mixing OSS 2.4 enum definitions with non-OSS 2.4 register offsets or masks.
- Changing enum spellings or numeric assignments and breaking source compatibility with generated driver code.

## Test/Build Signals

Compile coverage catches syntax errors, duplicate enum type definitions in a single include path, and missing constants in consumers. It does not prove that a numeric value matches hardware.

Useful validation signals include:

- Successful AMDGPU driver compilation with this header included beside the matching OSS 2.4 address and mask headers.
- Performance counter tests that return plausible counts when programmed with `IH_PERF_SEL`, `SRBM_PERFCOUNT1_SEL`, or `SDMA_PERF_SEL`.
- Tiling and format tests that exercise buffer, image, color, depth, and stencil format encodings.
- Debug-register smoke tests that select known debug blocks and receive stable responses.
- Hardware bring-up logs for interrupt routing, SDMA operation, and SRBM indexed access.
