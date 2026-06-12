# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_0_enum.h

## Purpose

`bif_5_0_enum.h` defines symbolic enum values for hardware field encodings used by the AMD BIF 5.0 register set and related AMDGPU register descriptions. It gives readable names to packed integer values for tiling modes, debug block selection, surface and buffer formats, cache policies, performance-monitor modes, and memory power controls.

The file is a companion to address and bitfield headers. It does not access hardware directly; instead, it lets driver code and generated register definitions use names such as `ARRAY_2D_TILED_THIN1`, `DBG_CLIENT_BLKID_sdma_0`, `FMT_BC7`, `PERFMON_COUNTER_MODE_ACCUM`, and `FORCE_DEEP_SLEEP_REQUEST` rather than hard-coded field literals.

## Important APIs and Data Structures

The public interface consists of 64 C `typedef enum` declarations inside the `BIF_5_0_ENUM_H` include guard. There are no functions, macros for register addresses, or structs.

The enum families are:

- Surface endian and tiling: `SurfaceEndian`, `ArrayMode`, `PipeTiling`, `BankTiling`, `GroupInterleave`, `RowTiling`, `BankSwapBytes`, `SampleSplitBytes`, `TileType`, `NonDispTilingOrder`, `MicroTileMode`, `TileSplit`, `SampleSplit`, `PipeConfig`, `NumBanks`, `BankWidth`, `BankHeight`, `BankWidthHeight`, and `MacroTileAspect`.
- Address configuration: `NumPipes`, `PipeInterleaveSize`, `BankInterleaveSize`, `NumShaderEngines`, `ShaderEngineTileSize`, `NumGPUs`, `MultiGPUTileSize`, `RowSize`, and `NumLowerPipes`.
- Debug block selectors: `DebugBlockId`, `DebugBlockId_OLD`, `DebugBlockId_BY2`, `DebugBlockId_BY4`, `DebugBlockId_BY8`, and `DebugBlockId_BY16`. These encode client/debug block identities at full density and reduced granularities.
- Render/depth/color formats and comparison behavior: `ColorTransform`, `CompareRef`, `ReadSize`, `DepthFormat`, `ZFormat`, `StencilFormat`, `CmaskMode`, `QuadExportFormat`, `QuadExportFormatOld`, `ColorFormat`, and `SurfaceFormat`.
- Buffer/image data and numeric formats: `BUF_DATA_FORMAT`, `IMG_DATA_FORMAT`, `BUF_NUM_FORMAT`, and `IMG_NUM_FORMAT`.
- Cache, memory, and performance controls: `GATCL1RequestType`, `TCC_CACHE_POLICIES`, `MTYPE`, `PERFMON_COUNTER_MODE`, `PERFMON_SPM_MODE`, `MEM_PWR_FORCE_CTRL`, `MEM_PWR_FORCE_CTRL2`, `MEM_PWR_DIS_CTRL`, `MEM_PWR_SEL_CTRL`, and `MEM_PWR_SEL_CTRL2`.
- Array-type and chip-shape constants: `SurfaceTiling`, `SurfaceArray`, `ColorArray`, `DepthArray`, and `ENUM_NUM_SIMD_PER_CU`.

Many values are small packed integers because they are intended to be inserted into register bitfields. For example, `SurfaceEndian` uses values 0 through 3, `CompareRef` uses values 0 through 7, `SurfaceFormat` uses values up to 0x3f, and the debug block enums map larger hardware client ID spaces.

## Control Flow

There is no runtime control flow. The header only declares enum constants. Its only conditional logic is the include guard:

- `#ifndef BIF_5_0_ENUM_H`
- `#define BIF_5_0_ENUM_H`
- enum declarations
- `#endif`

At compile time, the enum constants become typed integer names that can be used in C initializers, switch labels, register field composition, and debug-selection paths.

## Dependencies

This header has no `#include` directives and no direct dependency on other types. The enum values depend on AMD hardware field layouts: their numeric values must match the BIF 5.0 and surrounding GPU register specifications.

The practical dependency is on companion register headers that define addresses and field masks/shifts. This enum header supplies legal field values, while address headers identify registers and bitfield headers identify where those values are packed.

## Integration Points

The enum constants integrate with low-level AMDGPU register programming wherever a register field expects an encoded mode rather than an arbitrary number.

Key integration points include:

- Surface and memory layout programming, where tiling, pipe, bank, row, tile-split, and microtile enums describe how memory is addressed.
- Render target, depth/stencil, texture, image, and buffer setup, where format enums define hardware-visible pixel or element layouts.
- Debug and trace routing, where `DebugBlockId` variants select GPU clients such as SRBM, GRBM, RLC, SDMA, HDP, SMU, display, video, shader, color buffer, texture, and memory-controller blocks.
- Cache and memory coherency controls, where `GATCL1RequestType`, `TCC_CACHE_POLICIES`, and `MTYPE` encode request type, cache policy, and memory type.
- Performance monitoring, where `PERFMON_COUNTER_MODE` and `PERFMON_SPM_MODE` select accumulation, sampling, cycle-based modes, and streaming performance monitor output width/clamping.
- Memory power control, where the `MEM_PWR_*` enums encode force, disable, and dynamic sleep/shutdown policy selections.

## Risks

The enum names are readable, but the numeric values are the real hardware ABI. Renumbering, removing reserved values, or reusing an enum from the wrong ASIC generation can silently program invalid register fields.

Several enum sets describe similar domains with different encodings. For example, `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, and `IMG_DATA_FORMAT` overlap conceptually but are not interchangeable. Likewise, `PipeTiling`, `NumPipes`, and `PipeConfig` encode different hardware fields.

The debug block enums have multiple density variants. Selecting `DebugBlockId_BY4` values where a full `DebugBlockId` is expected would choose the wrong client, even though the names look related.

Reserved enum members are intentional placeholders for hardware encodings. Removing or collapsing them would change subsequent numeric meanings and break compatibility with generated register descriptions or hardware documentation.

## Test and Build Signals

The immediate build signal is successful compilation of source files that include this header and use the enum names. Since the file only declares constants, syntax errors or duplicate/conflicting declarations are the main compile-time failure mode.

Behavioral validation requires exercising the register programming paths that consume these values: surface creation, buffer/image format setup, debug mux selection, performance monitor setup, memory power control, and cache/coherency policy programming.

There are no standalone tests in this header. Useful validation is comparison against the authoritative generated register database for BIF 5.0 and runtime testing on matching hardware to confirm that selected enum values produce expected register behavior.
