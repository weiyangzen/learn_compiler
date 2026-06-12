# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_8_0_enum.h

## Purpose

`dce_8_0_enum.h` is a hardware register enumeration header for AMD DCE 8.0 display/GPU register programming. It provides C `typedef enum` names for numeric field encodings used by register headers and driver code that programs display, surface, memory tiling, debug, cache, and performance-monitoring state.

The file is declarative: it contains include guards, licensing text, and enum constants only. Its main value is preserving the exact hardware ABI numbers associated with each symbolic name so callers can write register fields with readable identifiers instead of raw hex literals.

## Important APIs/Data Structures

The exported API surface is the collection of enum typedefs. Important groups include:

- Surface and memory-layout encodings: `SurfaceEndian`, `ArrayMode`, `PipeTiling`, `BankTiling`, `GroupInterleave`, `RowTiling`, `BankSwapBytes`, `SampleSplitBytes`, `NumPipes`, `PipeInterleaveSize`, `BankInterleaveSize`, `NumShaderEngines`, `ShaderEngineTileSize`, `NumGPUs`, `MultiGPUTileSize`, `RowSize`, and `NumLowerPipes`.
- Debug block identifiers: `DebugBlockId`, `DebugBlockId_OLD`, and reduced/stride-specific debug maps `DebugBlockId_BY2`, `DebugBlockId_BY4`, `DebugBlockId_BY8`, and `DebugBlockId_BY16`.
- Render/depth/color format encodings: `CompareRef`, `ReadSize`, `DepthFormat`, `ZFormat`, `StencilFormat`, `CmaskMode`, `QuadExportFormat`, `QuadExportFormatOld`, `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, `IMG_DATA_FORMAT`, `BUF_NUM_FORMAT`, and `IMG_NUM_FORMAT`.
- Address-library style tiling descriptors: `TileType`, `NonDispTilingOrder`, `MicroTileMode`, `TileSplit`, `SampleSplit`, `PipeConfig`, `NumBanks`, `BankWidth`, `BankHeight`, `BankWidthHeight`, and `MacroTileAspect`.
- Cache and performance monitor encodings: `TCC_CACHE_POLICIES`, `PERFMON_COUNTER_MODE`, and `PERFMON_SPM_MODE`.
- Display-oriented array selection enums: `SurfaceTiling`, `SurfaceArray`, `ColorArray`, and `DepthArray`.

Most enums are compact bitfield domains with explicit hex values starting at zero. Several include reserved values to keep the symbolic list aligned with hardware encodings, for example `*_RESERVED_*` entries in format enums and debug block maps.

## Control Flow

There is no runtime control flow in this header. At compile time, inclusion is controlled by `#ifndef DCE_8_0_ENUM_H` / `#define DCE_8_0_ENUM_H`, ending with `#endif`.

Downstream control flow happens in consumers: driver code can switch on these enum values, select constants while composing register values, or compare decoded register fields against these names. Because every constant has an explicit numeric assignment, source order is not relied on for C auto-increment semantics except as a human-readable organization aid.

## Dependencies

The file has no `#include` dependencies and does not depend on other types, macros, or declarations. It only requires a C compiler that supports standard enum typedef syntax.

Its implicit dependency is the DCE 8.0 hardware register specification. The enum values must match the corresponding register bitfield definitions elsewhere in the AMD GPU register include tree and any code that writes those fields.

## Integration Points

This header is intended to be included by AMD GPU DRM register programming code and companion generated register headers for the DCE 8.0 ASIC generation. Integration points are primarily numeric:

- Register-field composition code can use values such as `ARRAY_2D_TILED_THIN1`, `ADDR_SURF_TILE_SPLIT_4KB`, `IMG_DATA_FORMAT_BC7`, or `PERFMON_COUNTER_MODE_ACCUM`.
- Debug/performance tooling can use `DebugBlockId` families to select hardware blocks for debug or counter collection.
- Surface allocation and display programming paths can use the tiling, array, endian, and format enums to keep DCE register writes synchronized with memory layout decisions.
- Compatibility paths may use both current and old debug block maps, indicated by separate `DebugBlockId` and `DebugBlockId_OLD` typedefs plus `BY2`/`BY4`/`BY8`/`BY16` variants.

Because the names are global C enum constants, this header also integrates through the global namespace. Any includer must tolerate identifiers such as `ARRAY_LINEAR`, `COLOR_INVALID`, `FMT_INVALID`, and `CONFIG_4_BANK`.

## Risks

- Numeric drift is the primary risk. Changing any assigned value would alter hardware programming behavior even if the C build still succeeds.
- The global enum constant namespace can collide with other register headers if included in broad translation units without naming isolation.
- Reserved values are semantically important. Removing or renumbering reserved entries can break code that expects exact hardware encodings or table indices.
- Several enum families describe similar concepts with different prefixes, such as `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, and `IMG_DATA_FORMAT`; using the wrong enum domain can compile while programming an invalid or unintended register field.
- The debug block maps have multiple versions and stride-reduced variants, so callers must choose the variant that matches the target register layout.
- Since this is a generated-style hardware header, manual edits are risky unless synchronized with the authoritative register specification.

## Test/Build Signals

Useful validation signals are compile-time and integration-build oriented:

- C compilation of AMD GPU DRM sources that include this header verifies syntax, include guard behavior, and identifier availability.
- Warnings or errors about redeclared enum constants would signal namespace conflicts with other included register headers.
- Driver build failures in files that compose DCE 8.0 register fields would expose renamed or removed constants.
- Hardware or emulator display tests are needed to validate semantic correctness, because the compiler cannot verify that enum numeric values match the ASIC specification.
- Debug/performance monitor tests that select blocks by ID are important for the `DebugBlockId*`, `PERFMON_COUNTER_MODE`, and `PERFMON_SPM_MODE` families.
