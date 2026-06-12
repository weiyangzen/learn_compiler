# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_2_enum.h

## Purpose
This header defines SMU 7.1.2 protocol constants and hardware enum domains used by AMD DRM driver code. It supplies named values for SMC messages, version/header metadata, ROM signature checks, tiling and memory layout configuration, debug block selection, surface and image formats, cache and performance monitor modes, and memory power-control states. The file is a declarative C header with no executable implementation.

## Important APIs/Data Structures
- The exported surface consists of preprocessor constants and C `typedef enum` declarations.
- Top-level constants describe address or sizing metadata such as `CG_SRBM_START_ADDR`, `CG_SRBM_END_ADDR`, RCU chain sizes, SFP ranges, SAMU/SMU key ranges, `SMC_VERSION_MAJOR`, `SMC_VERSION_MINOR`, `SMC_HEADER_SIZE`, and `ROM_SIGNATURE`.
- `SMC_MSG_*` constants define firmware command IDs for PHY lane control, DDI PHY control, cascade PLL control, x16 power-off, LCLK DPM configuration, cache flushes, BAPM/TDC/LPM/HTC/thermal/voltage/TDP/load-line configuration, PM enable/disable, NBDPM configuration, reset, and voltage commands.
- Tiling and address-layout enums include `SurfaceEndian`, `ArrayMode`, `PipeTiling`, `BankTiling`, `GroupInterleave`, `RowTiling`, `BankSwapBytes`, `SampleSplitBytes`, `NumPipes`, `PipeInterleaveSize`, `BankInterleaveSize`, `NumShaderEngines`, `ShaderEngineTileSize`, `NumGPUs`, `MultiGPUTileSize`, `RowSize`, `NumLowerPipes`, `TileType`, `NonDispTilingOrder`, `MicroTileMode`, `TileSplit`, `SampleSplit`, `PipeConfig`, `NumBanks`, `BankWidth`, `BankHeight`, `BankWidthHeight`, and `MacroTileAspect`.
- Debug client selection is represented by several related enums: `DebugBlockId`, `DebugBlockId_OLD`, `DebugBlockId_BY2`, `DebugBlockId_BY4`, `DebugBlockId_BY8`, and `DebugBlockId_BY16`.
- Rendering and resource format enums include `ColorTransform`, `CompareRef`, `ReadSize`, `DepthFormat`, `ZFormat`, `StencilFormat`, `CmaskMode`, `QuadExportFormat`, `QuadExportFormatOld`, `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, `IMG_DATA_FORMAT`, `BUF_NUM_FORMAT`, and `IMG_NUM_FORMAT`.
- System and control enums include `GATCL1RequestType`, `TCC_CACHE_POLICIES`, `MTYPE`, `PERFMON_COUNTER_MODE`, `PERFMON_SPM_MODE`, `SurfaceTiling`, `SurfaceArray`, `ColorArray`, `DepthArray`, `ENUM_NUM_SIMD_PER_CU`, `MEM_PWR_FORCE_CTRL`, `MEM_PWR_FORCE_CTRL2`, `MEM_PWR_DIS_CTRL`, `MEM_PWR_SEL_CTRL`, and `MEM_PWR_SEL_CTRL2`.

## Control Flow
There is no runtime control flow. The constants and enum values become compile-time tokens that callers place into register fields, firmware messages, packet fields, or configuration structures. Runtime behavior depends on the consumer: SMC message paths select a `SMC_MSG_*` value, register programming paths choose enum values for address layout or formats, and debug/performance paths choose block IDs or counter modes before writing the relevant hardware registers.

## Dependencies
- The file has no `#include` directives and depends only on the C compiler's enum and preprocessor support.
- The include guard is `SMU_7_1_2_ENUM_H`.
- It does not define register addresses or bit masks. Address selection is expected to come from the matching SMU 7.1.2 register definition headers, while bit placement is expected to come from mask/shift headers or caller-side field macros.
- Semantic correctness depends on the firmware and hardware register specification matching these numeric values exactly.

## Integration Points
- SMC firmware command code can use `SMC_MSG_*` values together with SMC mailbox registers from the companion address header.
- BIOS or firmware parsing code can use `ROM_SIGNATURE`, SMC version constants, and header-size metadata to validate SMU/ROM payloads.
- Surface, image, buffer, depth/stencil, CMASK, export-format, and numeric-format enums integrate with command stream construction and register programming for graphics resources.
- Tiling and address-configuration enums integrate with memory layout, surface addressing, pipe/bank distribution, macro tiling, sample split, and multi-GPU or shader-engine layout programming.
- Debug block ID enums integrate with debug routing for multiple generations or granularities of block selection.
- Cache, memory type, GATCL1 request, and perfmon mode enums integrate with memory-system policy and performance monitoring register fields.
- Memory power-control enums integrate with register fields that force, disable, or dynamically select memory light sleep, deep sleep, or shutdown behavior.

## Risks
- Enum values are ABI-like hardware constants. Renumbering, sorting, or collapsing aliases can silently program incorrect register fields or send unsupported firmware messages.
- Several enum families encode reserved values explicitly. Removing them can make later values appear contiguous but would change the meaning of hardware field values.
- Similar names in old/new or scaled debug enums can invite wrong-domain use, for example mixing `DebugBlockId` with `DebugBlockId_BY4`.
- Some domains use overlapping numeric ranges with different meanings, such as buffer versus image formats or memory power force versus select controls. Type names help in C, but values can still be cast or passed through untyped macros incorrectly.
- The file documents legal numeric values but not field positions, side effects, valid hardware states, or sequencing requirements. Consumers still need the matching register field definitions and SMU protocol rules.

## Test/Build Signals
- Successful C compilation of AMDGPU code including this header is the baseline signal.
- Static review should confirm that enum names remain in their intended domains, reserved slots retain their numeric values, and SMC message IDs match the firmware protocol.
- Useful compile-time consumers will catch missing names or duplicate typedef changes, but they generally will not catch a wrong numeric value if the symbol still exists.
- Runtime validation depends on hardware behavior: SMC command acceptance, surface/format programming correctness, debug block selection, perfmon sampling modes, cache/memory policy behavior, and memory power-state transitions on SMU 7.1.2 hardware.
