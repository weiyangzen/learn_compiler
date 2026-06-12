# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/oss/oss_3_0_enum.h

## Purpose
This generated-style AMDGPU ASIC register header defines OSS 3.0 symbolic enum values used when programming hardware register fields. It does not implement behavior; it names numeric encodings for interrupt clients, performance counters, register broadcast selectors, DMA and memory tiling modes, debug block IDs, render/depth/image formats, cache and memory policies, and memory power-control requests.

## Important APIs/Data Structures
- Header guard: `OSS_3_0_ENUM_H`.
- Interrupt and performance monitor selectors: `IH_CLIENT_ID`, `IH_PERF_SEL`, `SRBM_PERFCOUNT1_SEL`, `SDMA_PERF_SEL`, `PERFMON_COUNTER_MODE`, and `PERFMON_SPM_MODE`.
- Register routing selectors: `SYS_GRBM_GFX_INDEX_SEL` and `SRBM_GFX_CNTL_SEL`.
- Addressing and tiling enums: `SurfaceEndian`, `ArrayMode`, `PipeTiling`, `BankTiling`, `GroupInterleave`, `RowTiling`, `BankSwapBytes`, `SampleSplitBytes`, `NumPipes`, `PipeInterleaveSize`, `BankInterleaveSize`, `NumShaderEngines`, `ShaderEngineTileSize`, `NumGPUs`, `MultiGPUTileSize`, `RowSize`, `NumLowerPipes`, `TileType`, `NonDispTilingOrder`, `MicroTileMode`, `TileSplit`, `SampleSplit`, `PipeConfig`, `NumBanks`, `BankWidth`, `BankHeight`, `BankWidthHeight`, and `MacroTileAspect`.
- Debug block maps: `DebugBlockId`, legacy `DebugBlockId_OLD`, and grouped forms `DebugBlockId_BY2`, `DebugBlockId_BY4`, `DebugBlockId_BY8`, and `DebugBlockId_BY16`.
- Render, depth, buffer, and image formats: `ColorTransform`, `CompareRef`, `ReadSize`, `DepthFormat`, `ZFormat`, `StencilFormat`, `CmaskMode`, `QuadExportFormat`, `QuadExportFormatOld`, `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, `IMG_DATA_FORMAT`, `BUF_NUM_FORMAT`, and `IMG_NUM_FORMAT`.
- Cache, memory, and constants: `GATCL1RequestType`, `TCC_CACHE_POLICIES`, `MTYPE`, `ENUM_NUM_SIMD_PER_CU`, `MEM_PWR_FORCE_CTRL`, `MEM_PWR_FORCE_CTRL2`, `MEM_PWR_DIS_CTRL`, `MEM_PWR_SEL_CTRL`, and `MEM_PWR_SEL_CTRL2`.

## Control Flow
There is no runtime control flow in this file. Including code consumes these enums as compile-time constants and writes their hex values into register bitfields, command packets, or diagnostic selectors. The practical flow is value selection by driver logic elsewhere, then hardware register programming or decoding using these named constants.

## Dependencies
- The file is standalone C: it only uses `typedef enum` declarations and a preprocessor include guard.
- It depends semantically on the OSS 3.0 hardware register specification because every numeric value is a hardware ABI, but it has no textual `#include` dependencies.
- It is part of the AMD DRM ASIC register include tree, so related register offset and mask headers are expected to supply the fields into which these enum values are written.

## Integration Points
- AMDGPU interrupt handling can use `IH_CLIENT_ID` ranges to classify interrupt source IDs from display, VGA, capture, VIP, ROM, BIF, SRBM, UVD, VMC, RLC, PDMA, and clock-gating clients.
- Performance tooling and debug paths can use `IH_PERF_SEL`, `SRBM_PERFCOUNT1_SEL`, `SDMA_PERF_SEL`, `PERFMON_COUNTER_MODE`, and `PERFMON_SPM_MODE` when selecting hardware counters or streaming performance monitor behavior.
- Register access code can use `SYS_GRBM_GFX_INDEX_SEL` and `SRBM_GFX_CNTL_SEL` to target or broadcast blocks such as BIF, SDMA, UVD, VCE, ACP, SMU, SAM, ISP, and test logic.
- Address library or display/GPU memory setup code can map tiling, pipe, bank, shader-engine, row, tile-split, and macro-tile choices to the encoded values required by memory configuration registers.
- Command submission, surface setup, and image/buffer descriptor code can map DRM or internal format concepts onto `SurfaceFormat`, `ColorFormat`, `BUF_DATA_FORMAT`, `IMG_DATA_FORMAT`, `BUF_NUM_FORMAT`, and `IMG_NUM_FORMAT`.
- Debug and trace infrastructure can use the debug block enums to select hardware debug clients, including legacy and grouped selector encodings.

## Risks
- The values are hardware-facing ABI constants; renumbering or "cleaning up" enum entries would silently program incorrect register values.
- Several enums include reserved entries and historical spellings such as `RESEVERED0`; preserving those exact names may matter for compatibility with generated code or existing call sites.
- The debug block enums encode multiple related maps (`OLD`, `BY2`, `BY4`, `BY8`, `BY16`). Mixing maps can select the wrong debug block even when names look similar.
- Format enums overlap conceptually but are not interchangeable: for example `SurfaceFormat`, `ColorFormat`, `BUF_DATA_FORMAT`, and `IMG_DATA_FORMAT` use different value spaces.
- The header does not validate hardware generation at compile time; consumers must include it only for OSS 3.0-compatible ASIC paths.

## Test/Build Signals
- A basic build signal is that the header compiles as a standalone declaration set with no missing includes.
- Useful regression checks are compile coverage from AMDGPU files that include this ASIC register header and any generated-header consistency checks used by the register database pipeline.
- Runtime validation would come indirectly from interrupt decoding, performance-counter selection, surface/descriptor programming, debug block selection, and memory tiling behavior on OSS 3.0 hardware or emulation.
- There are no local tests or executable assertions in this file.
