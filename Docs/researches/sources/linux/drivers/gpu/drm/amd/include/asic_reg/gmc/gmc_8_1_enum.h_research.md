# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_1_enum.h

## Purpose

`gmc_8_1_enum.h` defines symbolic enum values for AMD GMC 8.1 register fields and related graphics-memory metadata. It complements the raw address macros in `gmc_8_1_d.h` and the bitfield masks/shifts in companion headers by naming legal field values for tiling, surface formats, debug block selection, cache policy, performance counters, and memory power controls.

The header is generated-style hardware documentation encoded as C typedef enums. It does not execute logic; it makes register programming and decoding more readable.

## Important APIs/Data Structures

The file consists of `typedef enum ... { ... } ...;` declarations. Important categories include:

- Endian and tiling enums: `SurfaceEndian`, `ArrayMode`, `PipeTiling`, `BankTiling`, `GroupInterleave`, `RowTiling`, `BankSwapBytes`, `SampleSplitBytes`, `TileType`, `NonDispTilingOrder`, `MicroTileMode`, `TileSplit`, `SampleSplit`, `PipeConfig`, `NumBanks`, `BankWidth`, `BankHeight`, `BankWidthHeight`, and `MacroTileAspect`.
- Address-configuration enums: `NumPipes`, `PipeInterleaveSize`, `BankInterleaveSize`, `NumShaderEngines`, `ShaderEngineTileSize`, `NumGPUs`, `MultiGPUTileSize`, `RowSize`, and `NumLowerPipes`.
- Debug selector enums: `DebugBlockId`, legacy `DebugBlockId_OLD`, and grouped variants `DebugBlockId_BY2`, `DebugBlockId_BY4`, `DebugBlockId_BY8`, and `DebugBlockId_BY16`.
- Render/depth/color format enums: `ColorTransform`, `CompareRef`, `ReadSize`, `DepthFormat`, `ZFormat`, `StencilFormat`, `CmaskMode`, `QuadExportFormat`, `QuadExportFormatOld`, `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, `IMG_DATA_FORMAT`, `BUF_NUM_FORMAT`, and `IMG_NUM_FORMAT`.
- Cache, memory type, and perfmon enums: `GATCL1RequestType`, `TCC_CACHE_POLICIES`, `MTYPE`, `PERFMON_COUNTER_MODE`, and `PERFMON_SPM_MODE`.
- Surface and array classification enums: `SurfaceTiling`, `SurfaceArray`, `ColorArray`, and `DepthArray`.
- Hardware cardinality and power-control enums: `ENUM_NUM_SIMD_PER_CU`, `MEM_PWR_FORCE_CTRL`, `MEM_PWR_FORCE_CTRL2`, `MEM_PWR_DIS_CTRL`, `MEM_PWR_SEL_CTRL`, and `MEM_PWR_SEL_CTRL2`.

These enum names are the API surface. Their numeric values are part of the hardware ABI for the associated register fields.

## Control Flow

There is no runtime control flow. The file only contributes type and constant declarations after the `GMC_8_1_ENUM_H` include guard passes.

Consumer code introduces control flow when it chooses one of these values based on hardware configuration, surface layout, VM state, debug mode, or power-management policy, then packs the selected value into a register field. Consumers may also decode a field and branch on the enum value for diagnostics or validation.

## Dependencies

This header has no `#include` dependencies. It depends conceptually on:

- Matching GMC 8.1 register field definitions in the shift/mask header.
- Register address macros in `gmc_8_1_d.h` for the registers that carry these field values.
- Driver code that maps higher-level AMDGPU concepts such as buffer formats, image formats, tiling modes, debug block IDs, and memory power policy to these hardware values.

Because the enum tag names are broad, inclusion order and global namespace conflicts matter in C translation units that include multiple generated ASIC headers.

## Integration Points

The enum values are consumed wherever GMC 8.1 fields are programmed or decoded:

- Surface creation and command submission paths can map resource layout to `ArrayMode`, tile split, bank, pipe, and macro-tile values.
- Display, color, depth, texture, and buffer paths can map render or image formats to `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, `IMG_DATA_FORMAT`, and number-format enums.
- Debug and performance tooling can use the debug block IDs and perfmon modes to select hardware blocks and counter behavior.
- VM/cache configuration can use `GATCL1RequestType`, `TCC_CACHE_POLICIES`, and `MTYPE` to express cache and memory transaction behavior.
- Power-management code can use `MEM_PWR_*` enums to express memory light sleep, deep sleep, shutdown, and dynamic policy selections.

The header is most useful when paired with field macros that define where each enum value belongs inside a specific register.

## Risks

- The enums provide symbolic names but no validation that a value is legal for a particular register field. Some values are valid only in specific fields or hardware modes.
- Enum names are globally visible C identifiers. Including multiple ASIC enum headers with duplicate typedef or enumerator names can create compile conflicts unless the surrounding driver selects one generation-specific header path.
- Legacy and grouped debug block enums have different numbering schemes. Using `DebugBlockId_OLD` or `DebugBlockId_BY*` values where a current `DebugBlockId` value is expected can select the wrong debug block.
- Reserved format and debug values are explicitly named. Accidentally using a reserved value may compile while producing undefined or unsupported hardware behavior.
- Numeric contracts are generation-specific. Values that look shared across GMC generations still need confirmation against the matching generated header.

## Test/Build Signals

Relevant signals include:

- C compilation of GMC 8.1 consumers without duplicate enum/type definition errors.
- Build coverage for code that packs these enum values with the matching shift/mask macros.
- Runtime validation that selected tiling, array, pipe, bank, and format modes produce correct buffer layout and rendering results on GMC 8.1 hardware.
- Diagnostic paths should decode debug block and perfmon modes consistently with hardware readbacks.
- Power-management testing should verify that `MEM_PWR_*` selections do not cause memory-controller hangs, failed resumes, or unexpected performance counter behavior.
